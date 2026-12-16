# Architecture: modules, DI, layering and request lifecycle

## Module boundaries

- **SHOULD** follow existing module boundaries first. Create one feature module per bounded capability (`invoices`, `payments`), not per technical type (`controllers`, `services`).
- **SHOULD** keep a simple feature simple. A CRUD endpoint with no business rules does not need domain, application, port and adapter layers.
- **MUST** export from a module only what other modules need. Other modules consume those exports, never reach into another module's files.
- **MUST** avoid circular module and provider dependencies. Treat `forwardRef()` as a design smell: extract the shared piece into its own module, or invert the dependency with an event or a port. Use it only with a written reason.
- **MUST** keep shared/common libraries free of feature internals. `libs/common` never imports from a feature module.
- **MUST** run the repository's boundary checks (eslint-plugin-boundaries, dependency-cruiser, Nx module boundaries) when configured.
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

- **MUST** keep business rules out of controllers, resolvers, guards, interceptors, pipes and filters. Guards decide "may this principal call this route"; services decide "may this principal act on this record".
- **SHOULD** bind ports to adapters with explicit tokens (`{ provide: INVOICE_REPOSITORY, useClass: PrismaInvoiceRepository }`) so tests can override them.
- **MUST** map domain errors to transport errors in one place (an exception filter or the controller layer), not by throwing `HttpException` from the domain.

## Providers and scope

- **SHOULD** keep providers singleton (default scope). Request-scoped providers make every dependent provider request-scoped too and cost performance.
- **SHOULD** carry request context (request ID, principal, tenant) through `AsyncLocalStorage` (e.g. `nestjs-cls`) instead of request-scoped providers, where the repo doesn't already have a convention.
- **MUST NOT** hold per-request or per-user data in singleton fields.
- **MUST** clean up resources in `onModuleDestroy` / `beforeApplicationShutdown` (connections, intervals, consumers).

## Request lifecycle

Order: middleware → guards → interceptors (before) → pipes → handler → interceptors (after) → exception filters.

- **MUST** place each concern in the correct stage: authentication and coarse authorization in guards; validation and transformation in pipes; logging, timing, response mapping and timeouts in interceptors; error mapping in filters.
- **MUST** know which globals are registered in `main.ts` vs `APP_GUARD`/`APP_PIPE`/`APP_INTERCEPTOR`/`APP_FILTER` providers. Globals registered in `main.ts` with `useGlobal*` do not apply in hybrid microservice apps or to tests that don't bootstrap through `main.ts`; prefer the `APP_*` provider form.
- **MUST** remember guards run before pipes: a guard sees raw, unvalidated params and body.
- **(GraphQL)** Use `GqlExecutionContext` in guards and interceptors. Interceptors and filters need GraphQL-aware variants.
- **(Microservices)** Message handlers get guards, pipes and filters through `RpcException`-aware variants; HTTP-only middleware does not run.

## TypeScript

- **MUST** use strict TypeScript. No `any`. Use `unknown` plus validation at boundaries.
- **MUST** handle optional and nullable values deliberately. No non-null assertions to silence the compiler without a guarantee.
- **SHOULD** use string-literal unions or enums with exhaustive `never` checks for statuses and states.
- **SHOULD** use branded types for identifiers where mixing IDs is a risk (`TenantId`, `InvoiceId`).
