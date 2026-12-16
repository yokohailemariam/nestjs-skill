# Async work and integrations: queues, jobs, events, webhooks and outbound APIs

## Queues and background jobs

- **SHOULD** use the repo's queue (BullMQ via `@nestjs/bullmq`, SQS, RabbitMQ, Kafka). Move slow, retryable or CPU-heavy work off the request path.
- **MUST** make every job handler idempotent. Jobs are delivered at least once; a retry must not create a second business effect.
- **MUST** put IDs and minimal data in job payloads, not full records or secrets. Re-read current state in the handler.
- **MUST** carry tenant and actor IDs in the payload and re-check authorization or state in the handler where the action is user-initiated.
- **MUST** configure bounded retries with backoff, and a dead-letter or failed-job path that is monitored.
- **SHOULD** set job timeouts, concurrency limits per queue, and rate limits for jobs calling external APIs.
- **SHOULD** propagate the correlation ID into jobs and their logs.

## Scheduled jobs

- **MUST** remember `@nestjs/schedule` cron jobs run in every instance. Use a distributed lock, a single scheduler instance, or queue-based repeatable jobs to run them once.
- **MUST** make scheduled jobs idempotent and resumable (process in batches, checkpoint progress).
- **SHOULD** define the time zone explicitly for cron expressions.

## Domain events and the outbox

- **SHOULD** use in-process events (`@nestjs/event-emitter`) only for side effects that may be lost on crash. They are not durable.
- **MUST** use the transactional outbox (write the event row in the same transaction as the state change, then relay it) when a side effect must reliably follow a commit: emails, ledger entries, integration events, search indexing.
- **MUST NOT** publish to a broker or call an external API inside an open database transaction.
- **MUST** version integration event schemas, and only make additive changes without a migration plan for consumers.
- **SHOULD** make consumers tolerate duplicates and out-of-order delivery (dedupe by event ID, check versions or timestamps).

## Incoming webhooks

- **MUST** verify the provider's signature over the exact raw request bytes. Enable the raw body (`NestFactory.create(AppModule, { rawBody: true })` and `req.rawBody`) for webhook routes; parsed-and-reserialized JSON won't match the signature.
- **MUST** reject stale timestamps and deduplicate by the provider's event ID (unique constraint) to prevent replay.
- **MUST** mark webhook routes public to the auth guard, while the signature check acts as their authentication.
- **SHOULD** acknowledge quickly (2xx) after persisting the event, and process it asynchronously in a job.
- **MUST** treat webhook content as untrusted input: validate the payload, and fetch the authoritative state from the provider's API for consequential actions where the provider recommends it.

## Outbound HTTP integrations

- **MUST** trace the documented method, path, params, envelope, authentication, pagination and error shape to the actual client. Report each discrepancy precisely.
- **MUST NOT** invent missing contract details or return fake success. Finish independent work and name the gap.
- **MUST** set connect and response timeouts on every outbound call (`HttpModule.register({ timeout })` or the client's equivalent).
- **MUST** retry only idempotent requests or those with an idempotency key, with bounded attempts, exponential backoff and jitter, and respect `Retry-After`.
- **SHOULD** use a circuit breaker or bulkhead for unreliable dependencies, and define the degraded behavior.
- **MUST** validate upstream responses with schemas before use; never pass them through to clients.
- **MUST** send an idempotency key on consequential upstream writes (payments, bookings) when the provider supports it, and reuse it on retry.
- **SHOULD** wrap each external API in one client class behind a port, so it can be faked in tests and swapped.
- **SHOULD** cache upstream tokens and refresh them with a single in-flight refresh per credential.

## WebSockets and realtime

- **MUST** authenticate the connection on handshake and re-check authorization per message or room join.
- **MUST** validate incoming message payloads like HTTP bodies.
- **SHOULD** use a shared adapter (Redis) for multi-instance broadcasts, and bound per-connection message rates.
