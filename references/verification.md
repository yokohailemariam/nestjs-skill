# Verification: select evidence by risk

## Ground rules

- **MUST** use repository fixtures, isolated test databases (e.g. Testcontainers or a disposable schema) and test accounts.
- **MUST NOT** cause live payments, real notifications (email, SMS, push) or production data changes.
- **MUST** for a blocked test, record the command or step, the reason, and the remaining uncertainty.
- **MUST** state that a mock establishes behavior against the fixture only, not against the real service or database.
- **SHOULD** test through Nest's testing module (`Test.createTestingModule`) with `overrideProvider` for external adapters, and through HTTP with `supertest` (or Fastify `inject`) for e2e, bootstrapping the same global pipes, guards and filters as production.
- **SHOULD** prefer integration tests against a real database engine over ORM mocks for queries, transactions and constraints.

## Evidence by change type

**MUST** collect the evidence for every row that matches the change. Combine rows for mixed changes.

| Change | Evidence to collect |
|---|---|
| Bug | Reproduce before the fix (failing test); exercise the fix and nearby regressions after |
| Domain logic or mapping | Unit tests for invalid, nullable, boundary and representative valid values |
| Validation / DTO | Unknown fields rejected, nested and array items validated, size limits enforced, type coercion correct |
| Protected endpoint | Requests as anonymous, allowed, denied role, wrong owner and wrong tenant. Verify no data returned, no write and correct status (401/403/404) on denial |
| Every transport | Same authorization result through REST, GraphQL, WebSocket and message handlers where the operation is exposed |
| Consequential write | Concurrent duplicate, lost response then replay with the same key, same key with different payload. Assert exactly one business effect |
| Transaction | Failure midway leaves no partial state; side effects not emitted on rollback |
| Concurrency | Parallel updates to the same record or balance: no lost update, no negative balance, conflict returned |
| Migration | Up on a disposable database with representative data; old code still works against the new schema; rollback or forward-fix plan |
| Cache | Warm as tenant A, read as tenant B, change permissions, mutate; check freshness and isolation |
| Job or consumer | Duplicate delivery, retry after partial failure, poison message reaches dead-letter path |
| Webhook | Valid signature, invalid signature, stale timestamp, replayed event ID |
| Outbound integration | Contract fixtures, malformed response, timeout, 429 with `Retry-After`, 5xx with retry exhaustion |
| Contract change | Generated OpenAPI/GraphQL schema diff reviewed; breaking changes listed |
| Release | Required CI, config validation, migration compatibility, rollback path, and a smoke test in an authorized environment |
