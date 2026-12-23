---
name: enterprise-nestjs-api
description: Use when building, debugging, refactoring or reviewing NestJS and TypeScript backends, including modules and DI, REST or GraphQL APIs, validation, auth and multi-tenancy, persistence and transactions, queues, events, webhooks, integrations, observability, shared utilities, testing or releases. Not for frontend work or generic writing.
---

# Enterprise NestJS backend development

## Decide scope first

- Resolve conflicts in this order: current user instructions, then applicable repository instructions and accepted architecture decisions, then these defaults. Respect higher-level constraints.
- Rules are required within their scope. Rules marked **SHOULD** are defaults: deviate when evidence favors another approach, and state the reason.
- Tags mark rules that apply only to one platform or surface: **(Express)**, **(Fastify)**, **(GraphQL)**, **(Microservices)**. Untagged rules apply everywhere. ORM-specific notes name the ORM (Prisma, TypeORM, MikroORM, Drizzle). Never apply one platform's or ORM's APIs to another.
- If a material conflict leaves permissions, data exposure, data loss or irreversible behavior unclear, ask one focused question and continue with independent work meanwhile. State consequential assumptions.

Mode:
- **Review:** inspect without editing. Lead with concrete findings ordered by severity, each with location, impact and reproduction.
- **Plan:** give decisions, tradeoffs, migration steps and acceptance tests.
- **Implement:** complete the affected flow end to end (contract, validation, auth, persistence, side effects, tests) and verify it. Keep a one-line fix small.

## Inspect before editing

1. Check the working tree and preserve unrelated changes. Read applicable AGENTS.md, CLAUDE.md, contribution rules, README, architecture notes and accepted ADRs where present.
2. Locate the owning app or library (Nest monorepo, Nx, Turborepo), package manager, lockfile, scripts, CI, TypeScript and lint settings. Check installed versions of `@nestjs/*`, Node.js, TypeScript, the ORM and relevant libraries. Verify uncertain APIs against documentation for the installed version.
3. Trace a similar feature from controller/resolver to service to persistence to tests. Identify: HTTP platform (Express or Fastify), API style (REST, GraphQL, message patterns), global pipes/guards/interceptors/filters in `main.ts` and `AppModule`, validation library, auth and authorization model, tenancy model, ORM and transaction pattern, queues, cache, config and observability. List the shared code the change can reuse (`common/`, `libs/`, base DTOs, decorators, test factories).
4. Define the actor, entry point, operation, expected result, failure modes and observable acceptance criteria. Ask only when missing information changes the design materially.

## Load only relevant guidance

Read the matching files before changing that area. Combine rows for mixed flows. Skip unrelated files. The mandatory rules below always apply; the reference files add detail and do not repeat them.

| Changed surface | Guidance |
|---|---|
| Modules, providers, DI, layering, request lifecycle, adding or extracting shared code | [Architecture](references/architecture.md) |
| Controllers, resolvers, DTOs, validation, errors, OpenAPI, versioning, pagination | [API contract](references/api.md) |
| Entities, repositories, transactions, migrations, caching, money and dates | [Data](references/data.md) |
| Authentication, authorization, tenancy, secrets, uploads, outbound requests, dependencies | [Security and privacy](references/security.md) |
| Queues, scheduled jobs, events, outbox, webhooks, external integrations | [Async and integrations](references/async.md) |
| Config, logging, metrics, health, shutdown, performance, migrations in release | [Operations](references/operations.md) |
| Selecting tests for risky changes or checking readiness | [Verification](references/verification.md) |
| Writing a protected endpoint, response mapping, idempotent write, webhook or job | [Examples](references/examples.md) |

## Mandatory implementation rules

- Follow existing patterns. Preserve public API contracts unless changing them is in scope. Avoid unrelated rewrites, upgrades, new vendors and speculative layers. Justify new dependencies and keep the correct lockfile updated.
- Reuse before writing: use what the repo, Nest or an installed dependency already provides. Keep one implementation of each rule and cross-cutting concern, placed as [Architecture](references/architecture.md#shared-code-and-reuse) describes.
- Keep controllers and resolvers thin: map the transport input to a validated DTO, take the authenticated principal, call one application service method, map the result to a response DTO. Business rules live in services or the domain, never in controllers, resolvers, guards, pipes, interceptors or filters.
- Validate every external input at the boundary (body, query, params, headers, message payloads, webhook bodies, environment). Strip or reject unknown properties. No new `any`, unchecked casts or lint suppressions to force a pass.
- Deny by default. Every endpoint, resolver field and message handler is authenticated unless it is explicitly marked public. Enforce authorization on the server against the actual actor, tenant and resource, including inside services for record-level checks. Derive tenant from the authenticated principal, never from a client-supplied value alone. Load tenant-owned records scoped by tenant, so a foreign ID returns 404 like a missing one.
- Never return persistence entities or raw upstream responses. Map to explicit response DTOs. Never leak stack traces, SQL, ORM error text, file paths, upstream error bodies, internal IDs of other tenants or secrets through responses, errors, logs or events.
- Keep each write consistent: use a transaction for multi-row changes, make consequential operations idempotent on the server, and publish side effects (events, emails, jobs) only after commit, using an outbox or equivalent where loss matters.
- Never invent contracts, business rules, upstream behavior or successful responses. If a dependency is missing, finish independent work, identify the exact gap, and do not present the flow as working.
- Set timeouts on every outbound call. Bound retries to idempotent operations. Keep the event loop free of long CPU work.

## Completion gate

1. Map each acceptance criterion to a test or observation. Follow required workspace checks. Run targeted tests first, then applicable typecheck, lint, unit, integration, e2e and build scripts with the project's package manager. Add regression coverage for changed behavior where feasible. Require negative authorization tests for changed protected boundaries, and replay or concurrency tests for consequential writes. If blocked, report the missing evidence.
2. For contract changes, check the generated OpenAPI or GraphQL schema against the intended change and note breaking changes. For migrations, run them up against a disposable database and confirm compatibility with the currently deployed code.
3. Review the final diff for scope, duplicated logic, module boundaries, security, data integrity and performance (N+1 queries, unbounded reads, missing indexes). Investigate failures, fix introduced regressions and rerun affected checks. Preserve failing tests. Label a failure pre-existing only with evidence.
4. Report the outcome and key paths, checks actually run with results, skipped checks with reasons, material assumptions, contract or migration impact, deviations and remaining risks. Omit empty sections. Never claim unverified work passed, or claim release readiness with unresolved blockers.
