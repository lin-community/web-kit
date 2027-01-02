# web-kit Architecture (`0.2.8`)

> Pure-Lin (`0` `unsafe`, `0` FFI), zero-reflection, white-box scan-resistant enterprise application framework layered over `lin-community/grove` (`grove.web` + `smart_http`). Requires `Lin >= 0.22.0`.

## 1. Acyclic DAG Layering & Dependencies

`web-kit` (import alias `web_kit`, successor to `sprout`) sits at the Tier 2 enterprise application layer directly above `grove.web` and `smart-http`, with zero circular dependencies:

```text
Layer 3 (App Composition) : src/app.lin, src/pipeline.lin, src/smart_http.lin, src/smart_http_spa.lin, src/test_client.lin
Layer 2 (Governance/Docs) : src/security.lin, src/validate.lin, src/openapi_docs.lin, src/codegen.lin, src/runtime_limit.lin
Layer 1 (Core Primitives) : src/route.lin, src/stores.lin, src/id.lin, src/errors.lin
```

### Direct Registry Dependencies (`lin.toml`)
- `lin-community/grove` (`>=0.8.2`, `features = ["web", "smart_http"]`): core HTTP context (`grove.web`), `StaticSpa`, `SecurityHeadersMiddleware`, and `grove.id` (`UuidV7`, `SecureToken`).
- `lin-community/smart-http` (`^0.2.0`): high-throughput HTTP/1.1 transport adapter (`src/smart_http.lin`, `src/smart_http_spa.lin`).
- `lin-community/json-schema` (`>=0.1.2`): startup-precompiled read-only `CompiledSchema` request validation.
- `lin-community/openapi` (`>=0.1.0`): frozen OpenAPI 3.1.0 JSON + Lin Cyan Editorial Swagger UI generation (`src/openapi_docs.lin`).
- `lin-community/resilience` (`>=0.1.0`): bounded dual-dimension IP + account `KeyedLimiter`.
- `lin-community/gen-kit` (`>=0.1.0`): optional compile-time `std.gen` route registration helper (`src/codegen.lin`).

## 2. Core Contracts & Lifecycle State Machine

1. **Startup Build & Freeze Gate (`App.Build()`)**:
   - Every registered `RouteSpec` defaults to `AuthPolicy.Unspecified`; `Build()` refuses any route without an explicit policy (`.Public`, `.Authenticated`, `.RequireRoles`, `.RequirePerms`).
   - In `EnvMode.Prod`, `Build()` enforces `jwtSecret.Len() >= 32` without weak placeholders, rejects `corsAllowCredentials = true` paired with `"*"`, forbids `exposeInternalErrors = true`, and disables `/openapi.json` & `/docs` unless explicitly gated for admin access.
   - All JSON Schemas (`additionalProperties: false` required when `allowExtraFields == false`), OpenAPI 3.1.0 JSON, and Swagger UI HTML are precompiled and frozen once during `Build()` for lock-free request-time reads.
2. **Request Dispatch Pipeline (`src/pipeline.lin`)**:
   - Request ID generation (`UuidV7Generator.Next()` -> `grove.id.UuidV7()`), `SecurityHeadersMiddleware`, `Server`/`X-Powered-By` stripping, bounded dual-dimension `KeyedLimiter` (ignoring `X-Forwarded-For`/`X-Real-Ip` by default via `trustProxyHeaders = false`), authenticator callback -> `Principal`, RBAC/permission check, strict `CompiledSchema` body validation, static `RouteHandler` execution, and `RedactSensitiveMap` audit recording.
3. **Lock-Free Readiness Probes (`GET /readyz`)**:
   - Named `ReadinessCheck` callbacks (`() -> Unit ! String`, capped at 64 unique safe ASCII names) are snapshotted under lock and executed strictly **outside** framework locks with panic recovery.
4. **In-Memory Zero-Port Testing (`src/test_client.lin`)**:
   - `TestClient.AsPrincipal` injects principals through an in-memory one-time slot strictly inside `DispatchWithPrincipal`; live `app.Start(addr)` listeners never read test slots or spoofable identity headers.

## 3. Failure Degradation & Security Boundaries

- **Fail-Closed Validation**: Extra JSON fields or duplicate keys fail with `400 ValidationFailed`; missing/invalid auth fails with `401`/`403`; readiness probe failure or panic returns sanitized `503 {"status":"not_ready","failed":[...]}` without leaking internal errors or secrets.
- **Upload & Static Asset Isolation**: `DetectUploadMagic` blocks executable/script spoofing (ELF/PE/PHP/HTML), `SafeUploadFilename` strips `../` and `\0`, and `MountStaticSpa` delegates symlink blocking (`fs.Lstat`) to `grove.web.StaticSpa`.
- **SQL Ordering Defense**: `ValidateOrderBy(raw, allowedCols)` enforces strict column-name whitelisting without dynamic expression evaluation.
- **Secret Redaction**: `RedactSensitiveMap` masks `password`, `secret`, `token`, `authorization`, `cookie`, `session`, `apikey`, `phone`, `idcard`, and related keys case-insensitively with `"[REDACTED]"`.

## 4. Explicit Non-Goals

- **No runtime reflection or dynamic expression `eval`**: routes and handlers are statically composed (or generated at compile time via `std.gen`) to eliminate SpEL/OGNL/reflection-gadget RCE classes.
- **No built-in distributed rate-limit cluster**: `resilience.KeyedLimiter` is single-process in-memory; multi-instance deployments integrate Redis or an edge gateway at the application layer.
- **No full-stack ORM/migration monolith**: database access is intentionally delegated to composable `db` / `orm` / `migrate` packages (or full-stack `arbor` when opinionated batteries-included conventions are preferred).
