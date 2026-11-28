# Kaivo shared observability library

- This repository provides logging, redaction, OpenTelemetry context and export, HTTP/gRPC/Asynq instrumentation, and the audit event contract. Services own their databases, business authorization, and entry points.
- Shared packages must not depend on backend or other business services. Callers configure service names. Keep sensitive information out of logs.
- Data owners maintain audit migrations and SQL. Commit critical writes and their audit records in the same local transaction.
- Accept gRPC correlation information only after authenticating the calling service. The logging interceptor does not replace business authorization.
- Use versioned releases for public APIs. Explain the compatibility impact of changes to released behavior. Never overwrite released tags or commit local replace directives.
- Run make fmt check after changing Go code. Use the source at the pinned versions to verify dependency and framework behavior.
- Use Conventional Commits. Include AI-Context, Decisions, Validation, and Follow-up in the commit body. Get authorization before committing or pushing.
- CLAUDE.md must reference only this file. Write documentation in English (this repository is public), keep it brief, and distinguish library verification from integration with real services.
