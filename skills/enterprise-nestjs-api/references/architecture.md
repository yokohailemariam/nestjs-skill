# Architecture: modules, DI, layering and request lifecycle

## Module boundaries

- **SHOULD** follow existing module boundaries first. Create one feature module per bounded capability (`invoices`, `payments`), not per technical type (`controllers`, `services`).
- **SHOULD** keep a simple feature simple. A CRUD endpoint with no business rules does not need domain, application, port and adapter layers.
- Export from a module only what other modules need. Other modules consume those exports, never reach into another module's files.
- Avoid circular module and provider dependencies. Treat `forwardRef()` as a design smell: extract the shared piece into its own module, or invert the dependency with an event or a port. Use it only with a written reason.
- Run the repository's boundary checks (eslint-plugin-boundaries, dependency-cruiser, Nx module boundaries) when configured.
- **SHOULD** use `@Global()` only for true platform concerns (config, logger, database connection). Feature modules are never global.
- **SHOULD** use dynamic modules (`forRoot`/`forRootAsync`/`register`) or `ConfigurableModuleBuilder` for configurable infrastructure modules, not ad hoc factories.

## Layering (when a feature needs it)

| Layer | Holds | May depend on |
|---|---|---|
| `domain/` | Entities as business objects, value objects, policies, domain errors. No Nest, ORM or HTTP imports | Nothing outside `domain/` |
| `application/` | Use-case services orchestrating domain logic through ports (interfaces + injection tokens) | `domain/`, its own ports |
| `infrastructure/` | Repositories, ORM mappings, API clients, queue producers implementing ports | `application/` ports, `domain/`, ORM and SDKs |
| `interface/` (or `api/`) | Controllers, resolvers, message handlers, request/response DTOs | `application/` services, DTOs |

Example layout (create only the folders you need):

```
src/invoices/
  domain/          invoice.ts, invoice.policy.ts, invoice.errors.ts
  application/     pay-invoice.service.ts, invoice.repository.port.ts
  infrastructure/  prisma-invoice.repository.ts, billing-api.client.ts
  interface/       invoices.controller.ts, dto/pay-invoice.dto.ts, dto/invoice.response.ts
  invoices.module.ts
```

- **SHOULD** bind ports to adapters with explicit tokens (`{ provide: INVOICE_REPOSITORY, useClass: PrismaInvoiceRepository }`) so tests can override them.

## Shared code and reuse

Before writing a helper, decorator, guard, pipe, interceptor, filter, base DTO, client or test factory, search the feature, `common/` and `libs/` by behavior as well as name. Take the first option that fits:

1. The repo already has it: use it. If it nearly fits, extend it without changing results for existing callers.
2. Nest, Node.js or an installed dependency provides it (`ParseUUIDPipe`, `PartialType`, `ConfigurableModuleBuilder`): use that directly, without a wrapper.
3. Otherwise write it in the place given below.

| Code | Lives in |
|---|---|
| Used by one feature | That feature's folder |
| Used by several features, no business meaning | `common/<concern>/`, or the repo's equivalent |
| Used by several features, carries a business rule | The feature that owns the rule, exported from its module |
| Used by several apps | A library in `libs/` |

Give each of these concerns one shared implementation from its first use, because a diverging copy becomes a security or data bug:

| Concern | Shared piece |
|---|---|
| Authentication and permissions | Global guards, `@Public()`, `@RequirePermissions()`, `@CurrentPrincipal()` |
| Tenant scoping | Repository helper or ORM extension |
| Errors | Domain error base class, `mapError`, global filter |
| Pagination | Page query DTO, page response shape, cursor encoding |
| Idempotency, outbox, webhook inbox | One service each, taking the caller's transaction |
| Outbound HTTP | Client factory with timeouts, retries and correlation ID |
| Money and dates | One module for arithmetic, parsing and formatting |
| Config, logging, redaction | Config and logger modules |
| Test setup | App bootstrap, authenticated request helper, data factories |

- For anything else, extract when a second caller needs the same rule and both would change for the same reason. Move it, switch both callers and delete the copies in the same change.
- Keep code separate when it only looks alike, such as two features' status enums or a request DTO and a response DTO.
- Name shared files by concern (`common/pagination/`), not `utils.ts` or `helpers.ts`. Shared code never imports from a feature module.
- **SHOULD** share behavior through functions and injected providers, not `BaseService` or generic CRUD inheritance.

## Providers and scope

- **SHOULD** keep providers singleton (default scope). Request-scoped providers make every dependent provider request-scoped too and cost performance.
- **SHOULD** carry request context (request ID, principal, tenant) through `AsyncLocalStorage` (e.g. `nestjs-cls`) instead of request-scoped providers, where the repo doesn't already have a convention.
- Never hold per-request or per-user data in singleton fields.
- Clean up resources in `onModuleDestroy` / `beforeApplicationShutdown` (connections, intervals, consumers).

## Request lifecycle

Order: middleware → guards → interceptors (before) → pipes → handler → interceptors (after) → exception filters.

- Place each concern in the correct stage: authentication and coarse authorization in guards; validation and transformation in pipes; logging, timing, response mapping and timeouts in interceptors; error mapping in filters.
- Know which globals are registered in `main.ts` vs `APP_GUARD`/`APP_PIPE`/`APP_INTERCEPTOR`/`APP_FILTER` providers. Globals registered in `main.ts` with `useGlobal*` do not apply in hybrid microservice apps or to tests that don't bootstrap through `main.ts`; prefer the `APP_*` provider form.
- Remember guards run before pipes: a guard sees raw, unvalidated params and body.
- **(GraphQL)** Use `GqlExecutionContext` in guards and interceptors. Interceptors and filters need GraphQL-aware variants.
- **(Microservices)** Message handlers get guards, pipes and filters through `RpcException`-aware variants; HTTP-only middleware does not run.

## TypeScript

- Use strict TypeScript, and `unknown` plus validation at boundaries.
- Handle optional and nullable values deliberately. No non-null assertions to silence the compiler without a guarantee.
- **SHOULD** use string-literal unions or enums with exhaustive `never` checks for statuses and states.
- **SHOULD** use branded types for identifiers where mixing IDs is a risk (`TenantId`, `InvoiceId`).
