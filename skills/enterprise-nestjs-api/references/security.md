# Security and privacy

Every rule in the Security sections is **MUST** unless it is marked **SHOULD**.

## Authentication

- Register authentication as a global guard (`APP_GUARD`) that denies by default. Mark intentionally anonymous routes with an explicit decorator (e.g. `@Public()`), and review every use of it.
- JWT: pin the accepted algorithms, verify signature, `exp`, `nbf`, `iss` and `aud`. Never accept `alg: none` or decode without verifying. Prefer asymmetric keys with rotation (JWKS) for multi-service setups.
- Keep access tokens short-lived. Rotate refresh tokens on use, detect reuse and revoke the token family, and store refresh tokens hashed.
- Cookie sessions: `Secure`, `HttpOnly`, `SameSite`; server-side invalidation on logout; session ID rotation on login and privilege change.
- Hash passwords with Argon2id or bcrypt at an appropriate cost. Never log, return or store plaintext credentials.
- Require re-authentication or step-up for sensitive operations (credential changes, payouts, permission changes, data exports).
- Rate-limit and lock out progressively on login, signup, OTP, password reset and token endpoints.

## Authorization

- Enforce two layers: route-level (guards with roles/permissions metadata) and record-level (in the service, after loading the record). A guard cannot see the record, so it cannot prevent IDOR alone.
- Use the repo's policy mechanism (CASL, a policy service, or domain policy functions). Keep policies in one place and test them directly.
- Derive tenant from the authenticated principal. A client-supplied tenant header or param may select among the principal's tenants only after a membership check.
- Load tenant-owned records scoped by tenant, so a foreign ID behaves like a missing one (404).
- Apply the same checks to every transport: REST, GraphQL resolvers and fields, WebSocket gateways, message handlers, and scheduled or queued jobs acting on behalf of a user.
- Service-to-service calls authenticate too (mTLS, signed tokens, or the platform's identity). Internal network location is not authorization.

## Input, output and injection

- Validate and constrain all input (see api.md). Reject unknown fields to prevent mass assignment.
- Parameterized queries only (see data.md). No string-built SQL, shell commands, regexes from user input, or template evaluation.
- Guard against prototype pollution: never deep-merge untrusted objects into config or defaults.
- SSRF: for any user-influenced outbound URL, allow-list hosts and schemes, resolve and block private, loopback and link-local ranges (including after redirects), and disable or limit redirects.
- File uploads: limit size and count at the platform level, allow-list types and verify content server-side, randomize names, store in private object storage, scan where required, and never serve uploads from the API origin with an executable content type. Prefer pre-signed direct-to-storage uploads for large files.
- Open redirects: redirect only to validated same-origin paths or allow-listed origins.

## Platform protections

- **SHOULD** enable `helmet` (Express) or `@fastify/helmet` (Fastify) with settings suitable for an API.
- Configure CORS with an explicit origin allow-list. Never reflect arbitrary origins with credentials.
- If browsers authenticate with cookies, protect state-changing routes against CSRF (SameSite plus origin check or token).
- Rate-limit with `@nestjs/throttler` or the gateway. Use a shared store (Redis) when running more than one instance. Set `trust proxy` (Express) / `trustProxy` (Fastify) correctly, or client IPs and rate limits will be wrong.
- Set body size limits and request timeouts at the platform level.
- Use least-privilege credentials for the database, queues, object storage and third-party APIs. Separate migration credentials from runtime credentials where possible.

## Secrets and configuration

- Load secrets from the environment or a secret manager through the config module. Never commit them, log them or return them in responses or errors.
- Never hardcode a secret or disable a check to make a build or test pass. Report the blocked state instead.

## Supply chain

- Commit the lockfile. Add no dependency without a clear need. Prefer well-maintained packages.
- Run configured dependency audits for dependency changes and as required by CI. Treat security releases of Nest, the HTTP platform, the ORM and auth libraries as urgent.

## Logging hygiene

- Never log credentials, tokens, cookies, authorization headers, personal data, payment data or full request/response bodies. Configure redaction in the logger (e.g. pino `redact` paths) by default.

# Privacy, compliance and audit

- **SHOULD** collect and store only the data a feature needs.
- **SHOULD** follow defined retention rules, and support data export and deletion where required.
- **SHOULD** encrypt highly sensitive fields at rest (application-level or column-level) where policy requires it.
- **SHOULD** audit-log security-relevant and regulated actions (logins, permission changes, financial operations, data exports, admin actions): actor ID, tenant ID, action, resource ID, time, outcome and correlation ID, in an append-only, access-restricted sink.
