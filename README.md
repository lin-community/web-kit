# web-kit

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-reflection, white-box scan-resistant enterprise application framework layered over [`lin-community/grove`](https://github.com/lin-community/grove) (`grove.web`).

> **Successor notice**: `lin-community/web-kit` (`0.2.8`, C16 import alias `web_kit`) supersedes `lin-community/sprout` with zero prefix bloat (`App`, `AppErrorKind`, `RouteHandler`, `RouteModule`) and built-in `BootSecurityOptions.trustProxyHeaders: Bool = false` by default.

- **Zero reflection & zero dynamic `eval`**: explicit static route composition and optional `std.gen` compile-time route code generation — immune to SpEL/OGNL/reflection-gadget RCE classes.
- **Fail-closed defaults (Kerckhoffs white-box security)**: every route defaults to `AuthPolicy.Unspecified` (refused by `Build()`), production startup enforces strict JWT secret / CORS / error-redaction / docs gates, and JSON request schemas fail closed against Mass Assignment (`"additionalProperties": false`).
- **Dual-track cryptographic IDs (via `grove.id`)**: `UuidV7Generator.Next()` delegates to `grove.id.UuidV7()` (RFC 9562 monotonic CSPRNG-UUIDv7 with real 48-bit UTC epoch ms and clock-rollback protection), `IsValidUuidV7()` reuses `grove.id.IsValidUuid()`, and `SecureToken256()` delegates to `grove.id.SecureToken(32)` (256-bit zero-timestamp Base64URL). `UuidV7Generator.NextAt()` retains deterministic clock-rollback testing support.
- **Lock-free readiness probes (`/readyz`)**: register named `ReadinessCheck` probes via `App.WithReadinessCheck(name, check)` (bounded to 64 unique safe ASCII names). Public `GET /readyz` snapshots probes under lock, releases the lock, and runs every probe outside framework locks (P8), returning `200 {"status":"ready"}` or sanitized `503 {"status":"not_ready","failed":[...]}` (catching panics and never leaking internal errors/secrets).
- **Startup precompilation**: JSON Schemas, OpenAPI 3.1.0 JSON, and Lin Cyan Editorial Swagger UI HTML are compiled and frozen once during `Build()` for lock-free request-time reads.
- **100% pure Lin**: zero `unsafe`, zero FFI, and pure registry dependencies only (`grove >= 0.7.0` with `features = ["web"]`, `json-schema >= 0.1.2`, `openapi >= 0.1.0`, `resilience >= 0.1.0`, `gen-kit >= 0.1.0`).

## Installation

Requires [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`:

```toml
[dependencies]
web_kit = { pkg = "lin-community/web-kit", version = "0.2.8" }
```

Then fetch dependencies:

```bash
lin fetch .
```

## Quick Start

```lin
import grove.web
import web_kit

const CREATE_USER_SCHEMA: String = "{\"type\":\"object\",\"required\":[\"name\"],\"properties\":{\"name\":{\"type\":\"string\",\"minLength\":1}},\"additionalProperties\":false}"

fun DemoAuth(ctx: ^web.Context) -> ?web_kit.Principal {
	match ctx.Header("Authorization") {
		.Some(v) => {
			if v == "Bearer demo-admin" {
				return .Some(web_kit.Principal{
					subject: "u-admin"
					roles: ["admin"]
					perms: ["sys:user:write"]
				})
			}
			.None
		}
		.None => .None
	}
}

pub fun BuildDemoApp() -> web_kit.App ! web_kit.AppError {
	var app = web_kit.App.New(web_kit.BootSecurityOptions{
		env: .Prod
		jwtSecret: "K9v#2mP8qL4xR7wZ1nF6cT3bY5jH0dS9"
		rateLimitPerMinute: 120
		maxRateLimitKeys: 65536
	}, .StandardRest)

	app.SetOpenApiMeta("Orders Service", "1.0.0")
	app.SetAuthenticator(DemoAuth)

	try app.AddRoute(web_kit.RouteSpec{
		method: "GET"
		path: "/health"
		summary: "Liveness probe"
		auth: .Public
	}, (ctx: ^web.Context, _: ?web_kit.Principal) => {
		ctx.JsonRaw(200, "{\"status\":\"ok\"}")
		.Ok(.())
	})

	try app.AddRoute(web_kit.RouteSpec{
		method: "POST"
		path: "/users"
		summary: "Create user"
		tag: "users"
		auth: .RequirePerms(["sys:user:write"])
		bodySchemaJson: CREATE_USER_SCHEMA
		audit: true
	}, (ctx: ^web.Context, p: ?web_kit.Principal) => {
		let actor = match p {
			.Some(pr) => pr.subject
			.None => ""
		}
		ctx.JsonRaw(200, "{\"createdBy\":\"" + actor + "\"}")
		.Ok(.())
	})

	app = try app.WithReadinessCheck("db", () => { .Ok(.()) })

	try app.Build()
	.Ok(app)
}
```

`GET /readyz` is mounted publicly alongside `/openapi.json` and `/docs`. All registered `ReadinessCheck` callbacks (`() -> Unit ! String`) run strictly outside framework locks (P8) with panic recovery; internal error messages and panic payloads are never leaked to clients.

### Zero-Port Testing with `TestClient`

```lin
let client = web_kit.TestClient.New(app).AsPrincipal(web_kit.Principal{
	subject: "u-admin"
	roles: ["admin"]
	perms: ["sys:user:write"]
})
let resp = client.Send(web.TestRequest{ method: "GET"; path: "/health" })
```

`TestClient.AsPrincipal` uses an in-memory one-time slot strictly inside `DispatchWithPrincipal`. Live servers created with `app.Start(addr)` never read test principal slots or spoofable identity headers.

## Core Security Defenses

1. **Deny-by-default routes**: `RouteSpec.auth` defaults to `.Unspecified`; `Build()` returns `.SecurityPolicyViolation` if any route omits an explicit policy.
2. **Zero reflection / zero `eval`**: direct static handler dispatch plus `ValidateOrderBy(raw, allowedCols)` strict SQL column whitelist validation.
3. **Production boot gates**: in `EnvMode.Prod`, `Build()` enforces `jwtSecret.Len() >= 32` without weak placeholders, forbids `corsAllowCredentials = true` with `"*"`, forbids `exposeInternalErrors = true`, and disables `/openapi.json` & `/docs` by default (or requires admin privileges when `exposeDocsInProd = true`).
4. **Mass Assignment protection**: when `RouteSpec.allowExtraFields == false` (default), `Build()` verifies object schemas declare `"additionalProperties": false` and rejects extra fields and duplicate JSON keys with `400 ValidationFailed`.
5. **Dual-track IDs & Principal isolation**: `UuidV7Generator.Next()` delegates to `grove.id.UuidV7()`, `IsValidUuidV7()` delegates canonical UUID syntax checking to `grove.id.IsValidUuid()`, and `SecureToken256()` delegates to `grove.id.SecureToken(32)`.
6. **Upload isolation**: `DetectUploadMagic` inspects binary headers (blocking ELF/PE/PHP/HTML/script spoofing), `SafeUploadFilename` strips path traversal (`../`) and NUL bytes (`\0`), and `MountStaticSpa` delegates to `grove.web.StaticSpa` (`fs.Lstat` symlink blocking).
7. **Bounded rate limiting & security headers**: dual-dimension IP + account `resilience.KeyedLimiter` capped at `maxRateLimitKeys`, `grove.web.SecurityHeadersMiddleware()`, and `Server`/`X-Powered-By` stripping. Proxy headers (`X-Forwarded-For` / `X-Real-Ip`) are ignored by default (`BootSecurityOptions.trustProxyHeaders = false`) to prevent rate-limit bypass via spoofed headers; enable `trustProxyHeaders = true` only behind a trusted reverse proxy (first comma-separated IP is trimmed, length-bounded, and rejected on CR/LF/control bytes).
8. **Redacted audit trail**: `RedactSensitiveMap` masks sensitive keys (`password`, `secret`, `token`, `authorization`, `cookie`, `session`, `apikey`, `phone`, `idcard`, etc.) case-insensitively with `"[REDACTED]"`.

## Performance Baselines

Measured with official `Lin 0.22.0` (`aarch64-macos`, `lin bench --opt speed --time 100ms --samples 3 .`) on `web-kit@0.2.8` (backed by `grove@0.9.0`, `smart-http@0.2.4`, `json-schema@0.1.7`, `resilience@0.1.7`):

| Benchmark | `0.2.8` Median | Mean | B/op | allocs/op | Notes |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchUuidV7Generate` | **253.6 ns** | 260.4 ns | **59 B** | **1** | Delegated to `grove.id.UuidV7()` (global monotonic OS CSPRNG) |
| `BenchBareGroveWebDispatchJson` | **2.5 µs** | 2.5 µs | 1.6 KB | 13 | Baseline bare `grove.web.App.Dispatch` (0 middleware) |
| `BenchWebKitDispatchAuthJson` | **6.2 µs** | 6.2 µs | 2.7 KB | 25 | Includes UUIDv7 `X-Request-Id`, `SecurityHeadersMiddleware`, auth, and perm check |
| `BenchWebKitDispatchValidatedBody` | **6.4 µs** | 6.4 µs | 2.8 KB | 25 | Precompiled read-only `json_schema.CompiledSchema` strict validation |
| `BenchWebKitRateLimitAndAudit` | **6.9 µs** | 6.9 µs | 3.0 KB | 27 | Auth + dual-dimension bounded `KeyedLimiter` + redacted audit record |

> **Bottleneck note**: `0.2.0` delegates `UuidV7Generator.Next()` to `grove.id.UuidV7()` to eliminate duplicate implementation code across the ecosystem. `grove.id.UuidV7()` invokes `std.rand.RandomBytes(10)` and `StringBuilder` per call (4 allocs / 144 B) instead of maintaining a separate buffered entropy pool; `grove.web` also composes per-request middleware closures when `appMws` is non-empty. No security checks were bypassed to tune these numbers.

## Known Limitations

- Rate limiting (`resilience.KeyedLimiter`) is single-process in-memory; multi-instance deployments should integrate a distributed store (e.g., Redis) at the application layer.
- `GenerateRoutesFromSnapshot` is an optional compile-time `std.gen` helper; generated registration code still passes through the same `App.Build()` security gates as manual `AddRoute` calls.
- Error envelopes support `ErrorEnvelopeStyle.StandardRest` and `ErrorEnvelopeStyle.RuoYi`; custom response wrappers can be built directly on `grove.web.Context`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
