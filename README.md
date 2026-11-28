# Kaivo Observability

Shared library for logging, OpenTelemetry tracing, metrics, and task instrumentation across backend, IAM, payment, ledger, settlement, and reconciliation services. Each service manages its own audit database.

| Package | Features |
| --- | --- |
| `logging` | `slog` JSON output, stdout, separate rotating access and runtime log files, a Hertz framework adapter, and shared configuration |
| `requestmeta` | `request_id` / `trace_id` in a Go context. Neither ID establishes identity or permissions. |
| `redact` | Recursively redacts structured fields without changing the caller's data |
| `audit` | Defines, validates, and redacts audit events and returns records for service storage adapters |
| `grpcobs` | gRPC access logs, a hook for verifying service identity, correlation ID propagation, and panic recovery |
| `tracing` | Explicit SDK setup, OTLP/gRPC export, a W3C carrier, and time-limited flushing |
| `metrics` | Explicit MeterProvider, cumulative OTLP/gRPC metrics, attribute filtering, and cardinality limits |
| `hertzobs` / `httpobs` | Root spans for public HTTP requests, server latency histograms, protocol outcome normalization, and safe outbound HTTP instrumentation |
| `asynqobs` | Spans for enqueue operations and each execution attempt, logs for retries, timeouts, and panics, and safe errors |

## v0.4.0 (unreleased)

This version adds a metrics provider and Hertz HTTP metrics middleware. In K8s, `logging.Load` now defaults to stdout instead of file output. Deployments that collect logs from files must set `AIPAY_LOG_OUTPUT=file` explicitly. When constructing `logging.Options` directly, the zero value of `Output` still selects file output. Callers that construct `logging.Options` positionally must supply the new field or use named fields.

## Service initialization

```go
options, level, err := logging.Load("ledger", os.Getenv)
if err != nil { return err }
logs, err := logging.Open(options, level)
if err != nil { return err }
defer logs.Close() // In the service entry point, drain requests before closing the logs and handle close errors.
logs.Runtime.Info("service starting")
// Pass logs.Runtime / logs.Access explicitly to components.
// For Hertz, call hlog.SetLogger(logs.Framework) before starting the service.
```

## Log output

`AIPAY_LOG_OUTPUT` accepts `file` or `stdout`. When it is unset, a nonempty `KUBERNETES_SERVICE_HOST` selects stdout. Otherwise, the default is file. Set `AIPAY_LOG_OUTPUT=file` explicitly when a local or Compose stack needs log files.

- In `stdout` mode, access, runtime, and Hertz framework logs share a lock on standard output. Each JSON record uses a single write. Framework logs use `log_type=runtime`. The library reports consecutive write failures to stderr only once and resets the count after recovery. It validates rotation settings and skips file and directory operations. In K8s, kubelet handles rotation.
- In `file` mode, each process uses its own writable directory. `AIPAY_LOG_DIR` defaults to `./logs`. Access logs go to `access.log` and runtime logs to `runtime.log`. The rotation settings `AIPAY_LOG_MAX_SIZE_MB`, `AIPAY_LOG_MAX_BACKUPS`, and `AIPAY_LOG_MAX_AGE_DAYS` default to 50, 5, and 14, respectively. New directories use mode 0700 and new files use 0600. Backup cleanup runs asynchronously after opening or rotating a file.

Both modes use UTC timestamps, `service`, `instance`, `log_type`, trace correlation, and structured redaction. `AIPAY_LOG_LEVEL` defaults to `info` and filters only runtime and framework logs. The library generates an instance ID when `AIPAY_INSTANCE_ID` is empty. Callers should use stable service names and safe log messages. Audit records still go to the owning service's database.

## Metrics configuration

`metrics.Load(os.Getenv)` reads the settings below. With an empty endpoint, the SDK MeterProvider still lets callers register instruments and record measurements. It has no reader and does not connect to the Collector. With an endpoint, PeriodicReader pushes cumulative values. Pass the provider explicitly throughout.

| `AIPAY_METRICS_` suffix | Default | Constraints |
| --- | --- | --- |
| `ENDPOINT` | Empty | Uses the same validation as tracing. Accepts `http(s)://host:port`. Credentials, application paths, and query strings are prohibited. |
| `ALLOW_INSECURE` | `false` | Plaintext endpoints outside loopback require explicit opt-in. |
| `CA_FILE` / `CERT_FILE` / `KEY_FILE` | Empty | HTTPS uses TLS 1.3. A custom CA is optional. Configure the client certificate and private key together. |
| `INTERVAL` | `15s` | 1s to 5m, inclusive |
| `EXPORT_TIMEOUT` | `5s` | Positive and strictly less than the export interval |
| `SHUTDOWN_TIMEOUT` | `3s` | Positive and bounded by the caller's remaining time budget |
| `ENVIRONMENT` | `development` | Deployment environment, up to 64 bytes |
| `CARDINALITY_LIMIT` | `2000` | 100 to 100000 attribute combinations per instrument, including the overflow series |

Instruments use only the labels listed in the design. Values come from fixed enumerations, route templates, or deployment configuration. SDK views lowercase keys and replace dots and hyphens with underscores before checking for forbidden keys. The rules cover business and correlation IDs, transaction numbers, idempotency keys, network addresses, contact details, URLs, queries, and raw error messages. Services can check a key with `metrics.Forbidden(key)`. The provider disables exemplars to prevent them from exporting filtered attributes. Measurements over the limit go into the `otel.metric.overflow=true` series. The Prometheus label is `otel_metric_overflow`. [Full rules for forbidden keys](metrics/attributes.go)

Services start and record metrics even when the Collector is offline. `ExportFailures()` counts failed batches. The library logs one safe warning per run of consecutive failures and one message on recovery. It does not retry failed batches. The next export still contains cumulative values.

### Hertz HTTP metrics

```go
cfg, err := metrics.Load(os.Getenv)
if err != nil { return err }
meters, err := metrics.Open(ctx, metrics.Options{
    Config: cfg, Service: service, Version: version, Instance: logs.InstanceID,
}, logs.Runtime)
if err != nil { return err }
// Register meters.Shutdown(drainCtx) in the service shutdown sequence. Call it after requests drain and before closing the logs.
observeHTTP, err := hertzobs.Metrics(meters.Provider(), "public_api")
if err != nil { return err }
h.Use(observeHTTP) // Register before recovery middleware and routes.
```

`kaivo.http.server.duration` records duration in seconds, with 11 bucket boundaries from 5 ms to 10 s. The labels are `listener`, `http_route`, `http_method`, and `http_status_code` as a string. Unmatched routes use `unmatched` and nonstandard methods use `_OTHER`. The caller configures a fixed name for each listener.

## gRPC integration

```go
observer, err := grpcobs.NewServer(logs.Access, logs.Runtime, verifyServiceIdentity)
if err != nil { return err }
server := grpc.NewServer(grpc.ChainUnaryInterceptor(observer.Unary(), authorize))
// On the client, add this to the existing connection options.
grpc.WithChainUnaryInterceptor(grpcobs.UnaryClient())
```

`verifyServiceIdentity(ctx)` must return a stable service name based on verified mTLS or service credentials. Never derive it from self-reported request headers. Creating an observer requires a verifier. If verification fails, the observer rejects the request without trusting its correlation IDs. It reads `x-request-id` / `x-trace-id` only after verification succeeds. If all correlation information is missing, it generates local IDs. Partially missing, duplicate, or invalid values return InvalidArgument. The service remains responsible for business authorization, resource ownership, and listening on a private network.

`grpcobs` propagates the request ID. With a valid OpenTelemetry SpanContext, it uses the SDK trace ID without depending on a private protobuf SDK. If populated, fields in an existing protobuf `RequestContext` should come from the same Go context. Service adapters must prevent values in the message body from overriding the established logging context. The client replaces old correlation metadata and preserves other fields without changing the caller's map. Public HTTP entry points always create a new root span. Workers restore context from the carrier as described below. Legacy calls without SDK context continue to use UUID trace IDs for compatibility.

Each inbound unary call produces one access log entry with the method, verified calling service, status code, and duration. It omits message bodies, full metadata dumps, raw errors, and panic values. Use `InfoContext` / `ErrorContext` for runtime logs to preserve correlation IDs across services. In servicekit, the official `otelgrpc` StatsHandler creates gRPC spans, including spans for streaming calls. Use it with connections authenticated by mTLS. The logging interceptor does not create duplicate RPC spans.

## Audit integration

Business logic uses the narrow `audit.Recorder` interface. Each service's storage adapter calls `audit.Prepare(ctx, service, event)` and maps the returned `audit.Record` to local sqlc parameters. Critical business changes and their audit records must use the same `pgx.Tx`. Return every error to the transaction owner. DDL, SQL, and migrations belong outside the shared library. The backend audit adapter is an existing example.

Each event must include a trusted actor, scope, stable action, object, and outcome. `accepted` means the operation was accepted for asynchronous processing. Record its final outcome in a separate event. Record failures and denials separately after the business transaction rolls back. Audit records are append-only, with no automatic cleanup. The writer cannot verify an actor's identity or enforce business idempotency. Summaries are limited to 12 KiB. Do not store complete objects, credentials, or requests. Structured redaction cannot guarantee the safety of arbitrary free text.

## Installation and verification

Callers use a released tag of this library. For workspace development, you can add this repository to `go.work`. Before delivery, verify dependencies on released versions with `GOWORK=off`. Keep local replace directives out of commits.

Run `make fmt check` to format the code, run vet, and run tests with the race detector. The library uses an in-process OTLP/gRPC receiver to verify export, resources, attribute filtering, cardinality overflow, and recovery from failures. It also verifies log output and Hertz metrics. The servicekit, service, and deployment repositories jointly verify the path from real services to the Collector, Prometheus, and Loki.

## Tracing configuration and compatibility

Applications use `tracing.Load(os.Getenv)` and `tracing.Open(ctx, tracing.Options{Config: cfg, Service: service, Version: version, Instance: logs.InstanceID}, logs.Runtime)` and pass `Runtime.Provider()` explicitly to HTTP, RPC, and task components. There is no global provider. Logs automatically use the current span's `trace_id`, `span_id`, and `trace_sampled`, overriding any manually supplied attributes with those names. The `request_id` remains a UUID. Once the SDK is in use, consumers must use a valid span context. The legacy UUID trace ID no longer identifies the trace.

| `AIPAY_TRACE_` suffix | Default / meaning |
| --- | --- |
| `ENDPOINT` | Empty by default. The SDK creates and propagates valid contexts without exporting spans. Set `http(s)://host:port` to use OTLP/gRPC. |
| `ALLOW_INSECURE` | `false`. Plaintext endpoints outside loopback require explicit opt-in. |
| `CA_FILE` / `CERT_FILE` / `KEY_FILE` | Empty by default. HTTPS uses TLS 1.3 and supports a custom CA. Configure the client certificate and private key together. |
| `SAMPLE_RATIO` | `1`. The root span sampling ratio is 0–1. Child spans follow their parent. Unsampled spans still have valid IDs. |
| `QUEUE_SIZE` / `BATCH_SIZE` | `2048` / `512` |
| `BATCH_INTERVAL` / `EXPORT_TIMEOUT` / `SHUTDOWN_TIMEOUT` | `1s` / `3s` / `3s` |
| `ENVIRONMENT` | `development` |

Resources include `service.name`, version, instance, and environment. An unavailable Collector does not affect startup, readiness, or service operations. When the buffer fills, the SDK drops spans without blocking requests. It logs one safe warning per run of consecutive export failures and a recovery event when exports resume. `ExportFailures()` counts failed batches. There is no replay from disk, so failed batches may be lost. During shutdown, drain calls and close dependencies, then call `Runtime.Shutdown(ctx)` with the process's remaining shutdown time. Close the logs last. Flush failures serve only as diagnostics.

`hertzobs.Middleware` must wrap the correlation ID, access log, and recovery middleware. It ignores traceparent from public requests, names spans by route template, and uses the caller's `Result` to detect business failures in HTTP 200 responses. `httpobs.Transport` records only the stable operation name, method, and status. It omits URLs, queries, and bodies. The span lasts until the response body is closed or read to the end. By default, the transport strips outbound traceparent/tracestate/baggage. Set `Propagate: true` only for explicitly trusted internal destinations. Keep it disabled on clients that can redirect to external domains.

## Asynq and persistent context

In a local transaction, the task owner encodes `asynqobs.NewMessage(ctx, type, payload)` and writes it to its own outbox along with the business changes. The carrier contains only bounded W3C traceparent/tracestate and a request ID. Never store baggage or authentication material. The dispatcher reads committed records and calls `Producer.Enqueue(freshContext, message, asynq.TaskID(stableID))`. Restoring the context carries over only correlation information. It does not reuse the original request's cancellation or deadline. The shared library provides neither an outbox table nor business transactions.

The producer span records the enqueue outcome. Each worker attempt has its own `span_id` / `execution_id`. Retries keep the task ID and original trace. Deferred tasks can set `Message.NewTrace=true` to start a new root span at execution time and link it to the enqueue span. Logs retain `origin_trace_id`. Standalone tasks without a carrier start a new root span. Invalid metadata returns SkipRetry. Access logs include the queue, task type and ID, attempt count, outcome, and duration. They omit payloads and raw errors. For a panic, the worker logs only a safe reason and stack trace. It preserves `errors.Is` retry signals and keeps raw handler errors out of Redis LastErr.

When using Asynq directly, set `Handler=observer.Middleware(handler)`, `ErrorHandler=observer`, `Logger=asynqobs.NewFrameworkLogger(runtimeLog)`, and `BaseContext: func() context.Context { return observer.BaseContext(workerContext) }` together. The last setting also lets the framework correlate its own timeout and lease errors with the execution span. Framework logs use only fixed event categories and never dump arbitrary formatting arguments. An execution timeout ends the observation. Go cannot forcibly stop a handler that ignores its context. Business logic must honor cancellation, enforce idempotency in the database, and prevent stale executions from writing. Prefer servicekit/queue for connection and process lifecycle management.

This library's race tests verify actual OTLP receipt, sampling and resources, queue overflow, Collector outages, time-limited flushing, context trust, HTTP propagation, and task failures. The full PostgreSQL → Redis/Asynq → gRPC/HTTP → Collector/Jaeger verification is in servicekit. These tests do not establish that payment or identity business logic has been implemented.

## Naming and compatibility

The project uses the **Kaivo** brand and the **Kaivodev** GitHub organization. The Go module has moved to `github.com/Kaivodev/observability`. Use `github.com/Kaivodev/*` with the same capitalization for `GOPRIVATE`. For now, protocol and signature identifiers and existing configuration keys keep their original values for compatibility. The rename does not change historical ledgers or protocol semantics. For scope and migration rules, see the [naming conventions](https://github.com/Kaivodev/docs/blob/main/design/naming.md).
