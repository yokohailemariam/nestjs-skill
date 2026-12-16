# Data: persistence, transactions, migrations and caching

## Modeling

- **MUST** represent these with suitable types and consistent conventions:
  - **Money:** integer minor units or a decimal type (`Decimal` in Prisma, `numeric` in Postgres), never JS floats. Always store the currency.
  - **Dates/times:** `timestamptz`/UTC for instants. `date` columns for date-only fields (birthdays, due dates). Wall time plus an IANA zone for recurring schedules. Test boundaries (midnight, DST, month and year ends).
  - **Identifiers:** UUID/ULID or the repo's convention. Never expose sequential IDs where enumeration is a risk.
  - **Statuses:** constrained values (enum or check constraint) with exhaustive handling in code.
- **MUST** enforce invariants in the database where possible: `NOT NULL`, foreign keys, unique constraints, check constraints. Application checks alone race.
- **SHOULD** keep persistence models separate from domain models and response DTOs where their responsibilities differ, and map explicitly.

## Queries

- **MUST** use parameterized queries or the ORM. No string-built SQL. Raw queries use the ORM's tagged/parameterized form (e.g. Prisma `$queryRaw` template, never `$queryRawUnsafe` with user input).
- **MUST** scope every tenant-owned query by tenant in the repository layer, so a missing filter can't happen in a service. Consider Postgres row-level security as defense in depth where the repo supports it.
- **MUST** avoid N+1 queries: use joins/includes, batched loads or DataLoader. Select only needed columns for hot or wide tables.
- **MUST** bound every read: pagination, `take`/`limit`, and maximum sizes. No unbounded `findMany()`.
- **SHOULD** add indexes for new filter, sort, join and uniqueness patterns, and check query plans for hot paths.

## Transactions and concurrency

- **MUST** wrap multi-row or multi-table changes that must succeed together in one transaction, using the repo's pattern (Prisma interactive `$transaction`, TypeORM `QueryRunner`/`DataSource.transaction`, MikroORM `em.transactional`, or a CLS-based transactional decorator).
- **MUST** keep external calls (HTTP, email, queue publishing) out of open transactions. Use the outbox pattern when a side effect must follow a commit reliably (see async.md).
- **SHOULD** use optimistic locking (version column or `updatedAt` precondition) where concurrent edits could silently overwrite. Return 409/412 on conflict.
- **SHOULD** use row locks (`SELECT … FOR UPDATE`) or atomic updates (`UPDATE … SET balance = balance - $1 WHERE balance >= $1`) for counters, balances and inventory. Never read-modify-write without a lock or condition.
- **MUST** for consequential writes (payments, bookings, transfers), enforce idempotency atomically with a unique `(tenant, operation_key)` constraint or equivalent. Store the result so a replay with the same key returns the original outcome; reject the same key with a different payload.

## Migrations

- **MUST** change schema only through versioned migrations committed with the code. **(TypeORM)** Never use `synchronize: true` outside throwaway local setups. **(Prisma)** Use `prisma migrate`, not `db push`, for shared environments.
- **MUST** keep migrations backward-compatible with the currently deployed code: expand (add nullable column / new table) → deploy code writing both → backfill → contract (drop old) in a later release.
- **MUST NOT** run destructive changes (drop, rename, type narrowing) without an explicit plan, backup and rollback note.
- **SHOULD** run large backfills in batches outside the migration transaction, and avoid long table locks (add indexes concurrently where supported).
- **MUST** review generated migrations by hand; ORMs generate drops and renames incorrectly.

## Caching

- **MUST** make cache behavior explicit for important data: what is cached, key, scope (global, tenant, user), TTL and what invalidates it.
- **MUST** include tenant and, where results vary by permission, user or role in every cache key for tenant-owned data. Default sensitive data to uncached.
- **MUST** invalidate on writes (and on permission changes where cached results depend on permissions). Treat the cache as disposable: the system must work, correctly, if it is empty.
- **SHOULD** use a shared store (Redis) for caches that must be consistent across instances. In-memory caches are per instance.
- **SHOULD** protect hot keys from stampedes (single-flight, jittered TTLs).
- **SHOULD NOT** apply `CacheInterceptor` to authenticated routes unless the key includes the principal and tenant.

## Data lifecycle

- **SHOULD** follow defined retention rules. Support export and deletion (including from backups' restore path, caches and search indexes) where required.
- **SHOULD** choose soft delete deliberately; if used, filter deleted rows by default and keep unique constraints correct.
