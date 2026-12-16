# Operations: configuration, observability, performance and release

## Configuration

- **MUST** load configuration through `@nestjs/config` (or the repo's equivalent) and validate it at startup with a schema (Zod, Joi or class-validator). Fail fast on missing or invalid values.
- **MUST** read configuration through typed config providers (`registerAs` namespaces or a typed config service), not scattered `process.env` access.
- **MUST** document required variables (e.g. `.env.example`) with safe placeholder values.
- **MUST NOT** commit real secrets, hardcode credentials or disable checks to work around missing configuration. Report the blocked state instead.

## Logging and tracing

- **SHOULD** use structured JSON logs (e.g. `nestjs-pino`) with consistent fields: timestamp, level, message, correlation ID, tenant ID, actor ID (IDs only), route, status, duration.
- **MUST** redact sensitive fields by default (see security.md, Logging hygiene).
- **SHOULD** generate or accept a correlation ID per request (`x-request-id` or W3C `traceparent`), store it in async context, include it in logs, error responses, outbound calls, jobs and events.
- **SHOULD** use OpenTelemetry or the repo's tracing for HTTP, database and queue spans where configured.
- **SHOULD** track errors and key business events with the project's existing observability tools. Don't add a new vendor without approval.
- **MUST** log unexpected errors once, at the boundary (exception filter or job runner), with the correlation ID; don't log and rethrow at every layer.

## Health and lifecycle

- **SHOULD** expose liveness and readiness endpoints (`@nestjs/terminus`). Readiness checks critical dependencies (database, cache, broker); liveness does not, so a dependency outage doesn't restart every pod.
- **MUST** call `app.enableShutdownHooks()` and drain gracefully on SIGTERM: stop accepting requests, finish in-flight requests and jobs within a timeout, close connections.
- **SHOULD** keep health endpoints unauthenticated but free of sensitive details.

## Performance and resilience

- **MUST** keep the event loop free: move CPU-heavy work (PDF generation, image processing, large exports, crypto loops) to queues or worker threads. Avoid sync filesystem and crypto APIs on request paths.
- **MUST** bound memory: stream large uploads, downloads and exports instead of buffering; paginate reads.
- **SHOULD** size database connection pools for the instance count and database limits; use a pooler (PgBouncer, Prisma Accelerate) where needed.
- **SHOULD** set latency targets (e.g. p95/p99 per endpoint) and compare the same endpoint under the same load before and after performance work. Report only measured improvements.
- **SHOULD** consider rate limits, quotas and failure behavior for external APIs and background work.
- **(Fastify)** **SHOULD** check plugin compatibility before switching or adding Express-only middleware.

## Release and change safety

- **SHOULD** make sure CI gates (typecheck, lint, unit, integration, e2e, build, migration check) pass before merge.
- **MUST** keep database migrations backward-compatible with the currently deployed code (expand → migrate → contract). Run migrations as a separate, observable step, not implicitly on every app boot in multi-instance deploys, unless the repo has a safe locking mechanism.
- **MUST** keep API and event contract changes backward-compatible, or versioned with a deprecation path.
- **SHOULD** ship risky or partial features behind feature flags.
- **SHOULD** know the rollback path for any change touching data, auth, payments or event schemas.
- **SHOULD** use preview or staging environments that never use production secrets or data.
