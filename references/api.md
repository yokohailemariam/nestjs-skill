# API contract: controllers, DTOs, validation, errors and documentation

## Controllers and resolvers

- **MUST** keep handlers thin: input DTO + principal in, one service call, response DTO out.
- **SHOULD** use the correct HTTP semantics: `GET` safe and idempotent, `PUT`/`DELETE` idempotent, `POST` for creation and non-idempotent commands, `PATCH` for partial updates. Return `201` with a location or ID for creation, `204` where there is no body.
- **SHOULD** keep resource naming, casing, envelope and pagination style consistent with the existing API.

## Validation

- **MUST** validate every request body, query, param and relevant header with DTOs and a validation pipe (or the repo's Zod pipe).
- **MUST** configure the class-validator `ValidationPipe` (when used) with `whitelist: true` and `forbidNonWhitelisted: true` to prevent mass assignment, and `transform: true` with explicit `@Type()` where conversion is needed.
- **MUST** validate nested objects with `@ValidateNested()` plus `@Type(() => Child)`, and arrays with `{ each: true }`. Without these, nested input is not validated.
- **MUST** constrain sizes: string max lengths, array max sizes, numeric ranges, request body size limits at the platform level.
- **MUST** treat query and path params as strings until transformed. Use `ParseUUIDPipe`, `ParseIntPipe` or DTO transforms; never trust implicit conversion.
- **MUST NOT** accept server-owned fields from clients (`tenantId`, `ownerId`, `role`, `status`, `createdAt`, prices computed by the server).
- **SHOULD** keep separate DTOs for create, update and response. Use mapped types (`PartialType`, `PickType`, `OmitType` from `@nestjs/swagger`) to derive them without duplicating rules.

## Responses

- **MUST** return explicit response DTOs built by a mapper. Never return ORM entities, Prisma models or upstream payloads directly; this leaks fields and couples the API to the schema.
- **SHOULD** if the repo uses `ClassSerializerInterceptor`, still map to dedicated response classes and `@Expose()` fields explicitly (with `excludeExtraneousValues`), instead of relying on `@Exclude()` on entities.
- **MUST** serialize money as integer minor units or decimal strings with currency, never floats. Serialize instants as ISO 8601 UTC and date-only fields as `YYYY-MM-DD`.

## Errors

- **MUST** use one error format across the API (the repo's existing envelope, or RFC 9457 `application/problem+json`): stable machine-readable `code`, human message, optional field errors, and the request/correlation ID.
- **MUST** map errors in one global exception filter: domain errors → specific 4xx; validation → 400/422 with field errors; unknown errors → 500 with a generic message.
- **MUST** distinguish 400/422 validation, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 412/428 precondition (optimistic locking), 429 throttled and 5xx.
- **SHOULD** return 404 rather than 403 for records in another tenant, so IDs can't be probed.
- **MUST NOT** expose stack traces, SQL, ORM error text, file paths or upstream error bodies to clients.

## Pagination, filtering and sorting

- **MUST** paginate every list endpoint. Enforce a maximum page size server-side.
- **SHOULD** prefer cursor (keyset) pagination for large or frequently changing collections; offset pagination only for small or admin datasets.
- **MUST** allow-list filter and sort fields. Never pass client field names or operators straight into a query builder.

## Versioning and compatibility

- **MUST** treat the published contract as a promise. Additive changes (new optional fields, new endpoints) are safe; removing or renaming fields, changing types, tightening validation or changing error codes are breaking.
- **SHOULD** use the repo's versioning scheme (`enableVersioning` with URI or header) for breaking changes, and mark deprecated fields and endpoints before removal.
- **MUST** report any breaking change explicitly in the final report.

## Documentation

- **SHOULD** keep OpenAPI accurate with `@nestjs/swagger` decorators or the CLI plugin: request and response DTOs, status codes, error shape and auth requirements.
- **SHOULD** check the generated spec (or GraphQL schema) diff for every contract change.
- **SHOULD** expose Swagger UI in production only if policy allows it, and never with live credentials pre-filled.

## GraphQL

- **(GraphQL)** **MUST** enforce query depth and complexity limits, and disable or restrict introspection in production per policy.
- **(GraphQL)** **MUST** authorize at field and resolver level where fields have different sensitivity, not only at the query root.
- **(GraphQL)** **MUST** batch relation loading with DataLoader (request-scoped loaders) to avoid N+1 queries.
- **(GraphQL)** **SHOULD** return typed domain errors through the repo's error convention instead of throwing raw exceptions.
