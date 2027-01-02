# web-kit

[English](README.md) | 简体中文

架在 [`lin-community/grove`](https://github.com/lin-community/grove)（`grove.web`）之上的纯 Lin、零反射、白盒抗扫描企业级应用骨架框架。

> **更名继任说明**：`lin-community/web-kit`（`0.2.8`，C16 下划线导入别名 `web_kit`）正式继任 `lin-community/sprout`，移除冗余前缀（`App`、`AppErrorKind`、`RouteHandler`、`RouteModule`），并默认内置安全修补 `BootSecurityOptions.trustProxyHeaders: Bool = false`。

- **零反射、零动态 `eval`**：所有路由、鉴权与可选的 `std.gen` 编译期路由代码生成均展开为静态直接调用，天然免疫 SpEL/OGNL/动态表达式注入类 RCE。
- **默认拒绝（Fail-Closed）白盒安全**：路由默认 `AuthPolicy.Unspecified`（未显式声明权限时 `Build()` 拒绝启动）；生产模式内置强密钥、CORS、错误脱敏与文档访问门禁；请求体校验默认强制 `"additionalProperties": false` 阻断 Mass Assignment。
- **双轨密码学 ID（复用 `grove.id`）**：`UuidV7Generator.Next()` 直接委托 `grove.id.UuidV7()`（RFC 9562 单调递增 CSPRNG-UUIDv7，真实 48 位 UTC Epoch 毫秒 + 时钟回拨保护），`IsValidUuidV7()` 复用 `grove.id.IsValidUuid()`，`SecureToken256()` 委托 `grove.id.SecureToken(32)`（无时间戳 256-bit Base64URL）；`UuidV7Generator.NextAt()` 保留确定性时钟回拨测试能力。
- **可插拔锁外就绪探针（`/readyz`）**：通过 `App.WithReadinessCheck(name, check)` 注册命名 `ReadinessCheck`（上限 64 个唯一安全 ASCII 名称）。公开 `GET /readyz` 在锁内快照探针列表并立即解锁，全程在锁外执行全部探针（P8），全部通过返回 `200 {"status":"ready"}`，任一失败或 panic 返回脱敏 `503 {"status":"not_ready","failed":[...]}`，绝不泄漏内部错误、密钥或堆栈。
- **启动期预编译 + 只读共享**：`json_schema.CompiledSchema`、OpenAPI 3.1.0 文档与 Lin Cyan Editorial 主题 Swagger UI 页面均在 `Build()` 一次冻结，请求热路径无锁读取。
- **100% 纯 Lin**：零 `unsafe`、零 FFI，全部依赖均为官方纯 Lin 注册表包（`grove >= 0.7.0` 启用 `features = ["web"]`、`json-schema >= 0.1.2`、`openapi >= 0.1.0`、`resilience >= 0.1.0`、`gen-kit >= 0.1.0`）。

## 安装

需要 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`：

```toml
[dependencies]
web_kit = { pkg = "lin-community/web-kit", version = "0.2.8" }
```

拉取依赖：

```bash
lin fetch .
```

## 快速上手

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
	}, .RuoYi)

	app.SetOpenApiMeta("订单服务 API", "1.0.0")
	app.SetAuthenticator(DemoAuth)

	try app.AddRoute(web_kit.RouteSpec{
		method: "GET"
		path: "/health"
		summary: "健康检查"
		auth: .Public
	}, (ctx: ^web.Context, _: ?web_kit.Principal) => {
		ctx.JsonRaw(200, "{\"code\":200,\"msg\":\"ok\",\"data\":null}")
		.Ok(.())
	})

	try app.AddRoute(web_kit.RouteSpec{
		method: "POST"
		path: "/users"
		summary: "创建用户"
		tag: "users"
		auth: .RequirePerms(["sys:user:write"])
		bodySchemaJson: CREATE_USER_SCHEMA
		audit: true
	}, (ctx: ^web.Context, p: ?web_kit.Principal) => {
		let actor = match p {
			.Some(pr) => pr.subject
			.None => ""
		}
		ctx.JsonRaw(200, "{\"code\":200,\"msg\":\"ok\",\"data\":{\"actor\":\"" + actor + "\"}}")
		.Ok(.())
	})

	app = try app.WithReadinessCheck("db", () => { .Ok(.()) })

	try app.Build()
	.Ok(app)
}
```

公开端点 `GET /readyz` 会自动挂载；所有注册的 `ReadinessCheck`（`() -> Unit ! String`）均在框架锁外执行（P8）并包裹 `recover` 捕获 panic，绝不向客户端泄漏内部错误信息、密钥或堆栈详情。

### 零端口内存测试（`TestClient`）

```lin
let client = web_kit.TestClient.New(app).AsPrincipal(web_kit.Principal{
	subject: "u-admin"
	roles: ["admin"]
	perms: ["sys:user:write"]
})
let resp = client.Send(web.TestRequest{ method: "GET"; path: "/health" })
```

`TestClient.AsPrincipal` 仅通过内存态一次性槽位走 `DispatchWithPrincipal`；`app.Start(addr)` 启动的线上 HTTP 服务绝不解析任何测试槽位或伪造身份请求头。

## 8 道白盒抗扫描安全防线

1. **Deny-by-Default 路由表**：`RouteSpec.auth` 默认为 `.Unspecified`，未显式声明 `.Public` / `.Authenticated` / `.RequirePerms` / `.RequireRoles` 时 `Build()` 返回 `.SecurityPolicyViolation`。
2. **零反射与白名单排序**：静态注册 + `ValidateOrderBy(raw, allowedCols)` 严格列白名单与方向校验，拦截 SQL 注入字符与未授权字段。
3. **生产模式启动自检**：`EnvMode.Prod` 下强检 `jwtSecret`（≥32 字节且禁止弱占位符）、禁止 `corsAllowCredentials = true` 搭配 `"*"`、禁止 `exposeInternalErrors = true`、默认隐藏 `/openapi.json` 与 `/docs`（开启 `exposeDocsInProd` 时默认要求管理员身份）。
4. **Mass Assignment 防护**：`RouteSpec.allowExtraFields` 默认 `false`，`Build()` 强检 object Schema 声明 `"additionalProperties": false`，请求期拒绝多余字段与重复 JSON 键并返回 `400 ValidationFailed`。
5. **双轨 ID 与 Principal 隔离**：`UuidV7Generator.Next()` 委托 `grove.id.UuidV7()`，`IsValidUuidV7()` 复用 `grove.id.IsValidUuid()`，`SecureToken256()` 委托 `grove.id.SecureToken(32)`。
6. **上传与静态文件隔离**：`DetectUploadMagic` 按二进制魔数识别类型（拦 ELF/PE/PHP/HTML/脚本伪装）、`SafeUploadFilename` 丢弃 `../` 与 `\0` 并签发 UUIDv7 文件名、`MountStaticSpa` 委托 `grove.web.StaticSpa` 经 `fs.Lstat` 阻断软链逃逸。
7. **有界双维度限流与安全响应头**：内置受 `maxRateLimitKeys` 上限保护的 IP + 账号双维度 `resilience.KeyedLimiter`，叠加 `grove.web.SecurityHeadersMiddleware()` 与 `Server`/`X-Powered-By` 擦除。默认忽略 `X-Forwarded-For` / `X-Real-Ip`（`BootSecurityOptions.trustProxyHeaders = false`）以防客户端伪造 IP 绕过限流；仅在受信任反向代理后显式开启 `trustProxyHeaders = true`（仅解析首段逗号分隔 IP，经去空白、长度上限及 CR/LF/控制字节拦截）。
8. **敏感字段脱敏与审计留痕**：`RedactSensitiveMap` 对大小写混合的 `password`/`secret`/`token`/`authorization`/`cookie`/`session`/`apikey`/`phone`/`idcard` 等字段统一替换为 `"[REDACTED]"`，并在审计记录中关联 UUIDv7 `requestId`。

## 性能基线（Performance Baselines）

基于官方 `Lin 0.22.0` 实测（`aarch64-macos`，`lin bench --opt speed --time 100ms --samples 3 .`，`web-kit@0.2.8`，联动 `grove@0.9.0`、`smart-http@0.2.4`、`json-schema@0.1.7`、`resilience@0.1.7`）：

| 基准项 | `0.2.8` 中位数（Median） | 均值（Mean） | B/op | allocs/op | 说明 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchUuidV7Generate` | **253.6 ns** | 260.4 ns | **59 B** | **1** | 委托 `grove.id.UuidV7()`（全局单调 OS CSPRNG） |
| `BenchBareGroveWebDispatchJson` | **2.5 µs** | 2.5 µs | 1.6 KB | 13 | 裸 `grove.web.App.Dispatch` 基线（0 中间件） |
| `BenchWebKitDispatchAuthJson` | **6.2 µs** | 6.2 µs | 2.7 KB | 25 | 完整 UUIDv7 `X-Request-Id` + `SecurityHeadersMiddleware` + 鉴权 + 权限校验 |
| `BenchWebKitDispatchValidatedBody` | **6.4 µs** | 6.4 µs | 2.8 KB | 25 | 预编译只读 `json_schema.CompiledSchema` 严格校验 |
| `BenchWebKitRateLimitAndAudit` | **6.9 µs** | 6.9 µs | 3.0 KB | 27 | 鉴权 + 有界双维度 `KeyedLimiter` + 脱敏审计记录 |

> **瓶颈说明**：`0.2.0` 将 `UuidV7Generator.Next()` 委托至 `grove.id.UuidV7()` 以消除跨包重复实现。`grove.id.UuidV7()` 每次调用直接请求 `std.rand.RandomBytes(10)` 与 `StringBuilder`（4 allocs / 144 B），不再单独维护熵缓冲池；同时 `grove.web` 在存在全局中间件时会按请求组合中间件闭包。所有基准均保持全量安全校验与 `b.Keep`，未做任何降安全调优。

## 已知限制（Known Limitations）

- 内置 `resilience.KeyedLimiter` 为单进程内存限流；多副本分布式部署时建议在业务层接入 Redis 等集中式限流器。
- `GenerateRoutesFromSnapshot` 为可选编译期 `std.gen` 辅助生成器；生成的静态注册代码与手写 `AddRoute` 共用同一套 `Build()` 安全门禁。
- 内置 `ErrorEnvelopeStyle.StandardRest` 与 `ErrorEnvelopeStyle.RuoYi` 两种错误信封；自定义成功响应结构可直接通过 `grove.web.Context` 输出。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
