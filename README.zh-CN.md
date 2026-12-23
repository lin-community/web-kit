# web-kit

架在 [`lin-community/grove`](https://github.com/lin-community/grove)（`grove.web`）之上的纯 Lin、零反射、白盒抗扫描企业级应用骨架框架。

> **更名继任说明**：`lin-community/web-kit`（`0.1.0`，C16 下划线导入别名 `web_kit`）正式继任 `lin-community/sprout`，移除冗余前缀（`App`、`AppErrorKind`、`RouteHandler`、`RouteModule`），并默认内置安全修补 `BootSecurityOptions.trustProxyHeaders: Bool = false`。

- **零反射、零动态 `eval`**：所有路由、鉴权与可选的 `std.gen` 编译期路由代码生成均展开为静态直接调用，天然免疫 SpEL/OGNL/动态表达式注入类 RCE。
- **默认拒绝（Fail-Closed）白盒安全**：路由默认 `AuthPolicy.Unspecified`（未显式声明权限时 `Build()` 拒绝启动）；生产模式内置强密钥、CORS、错误脱敏与文档访问门禁；请求体校验默认强制 `"additionalProperties": false` 阻断 Mass Assignment。
- **双轨密码学 ID**：业务主键与 `X-Request-Id` 使用 RFC 9562 单调递增 `CSPRNG-UUIDv7`（真实 UTC Epoch 毫秒 `SystemTime.Now().UnixMillis()` + `std.rand.RandomBytes` + 时钟回拨保护）；会话/CSRF/JWT `jti` 使用无时间戳 256-bit `SecureToken256()`。
- **启动期预编译 + 只读共享**：`json_schema.CompiledSchema`、OpenAPI 3.1.0 文档与 Lin Cyan Editorial 主题 Swagger UI 页面均在 `Build()` 一次冻结，请求热路径无锁读取。
- **100% 纯 Lin**：零 `unsafe`、零 FFI，全部依赖均为官方纯 Lin 注册表包。

## 安装

需要 [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0`（已基于 `Lin 0.20.2` 验证）：

```toml
[dependencies]
web_kit = { pkg = "lin-community/web-kit", version = ">=0.1.0" }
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

	try app.Build()
	.Ok(app)
}
```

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
5. **双轨 ID 与 Principal 隔离**：`UuidV7Generator`（真实 UTC 毫秒 + `std.rand.RandomBytes` + 时钟回拨单调递增）与 `SecureToken256()`（无时间戳 256-bit Base64URL）。
6. **上传与静态文件隔离**：`DetectUploadMagic` 按二进制魔数识别类型（拦 ELF/PE/PHP/HTML/脚本伪装）、`SafeUploadFilename` 丢弃 `../` 与 `\0` 并签发 UUIDv7 文件名、`MountStaticSpa` 委托 `grove.web.StaticSpa` 经 `fs.Lstat` 阻断软链逃逸。
7. **有界双维度限流与安全响应头**：内置受 `maxRateLimitKeys` 上限保护的 IP + 账号双维度 `resilience.KeyedLimiter`，叠加 `grove.web.SecurityHeadersMiddleware()` 与 `Server`/`X-Powered-By` 擦除。默认忽略 `X-Forwarded-For` / `X-Real-Ip`（`BootSecurityOptions.trustProxyHeaders = false`）以防客户端伪造 IP 绕过限流；仅在受信任反向代理后显式开启 `trustProxyHeaders = true`（仅解析首段逗号分隔 IP，经去空白、长度上限及 CR/LF/控制字节拦截）。
8. **敏感字段脱敏与审计留痕**：`RedactSensitiveMap` 对大小写混合的 `password`/`secret`/`token`/`authorization`/`cookie`/`session`/`apikey`/`phone`/`idcard` 等字段统一替换为 `"[REDACTED]"`，并在审计记录中关联 UUIDv7 `requestId`。

## 性能基线（Performance Baselines）

基于隔离官方 `Lin 0.20.2` 实测（`aarch64-macos`，`lin bench . --samples 5 --time 200ms`）：

| 基准项 | 中位数（Median） | 均值（Mean） | B/op | allocs/op | 说明 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchUuidV7Generate` | 1.7 µs | 1.7 µs | 59 B | 1 | 真实 UTC 毫秒 + `std.rand.RandomBytes` + `Channel[Bool]` 互斥 + 栈 `Array[U8, 36]` |
| `BenchBareGroveWebDispatchJson` | 29.9 µs | 32.1 µs | 3.6 KB | 32 | 裸 `grove.web.App.Dispatch` 基线（0 中间件） |
| `BenchWebKitDispatchAuthJson` | 61.8 µs | 61.5 µs | 5.0 KB | 49 | 完整 UUIDv7 `X-Request-Id` + `SecurityHeadersMiddleware` + 鉴权 + 权限校验 |
| `BenchWebKitDispatchValidatedBody` | 68.6 µs | 72.4 µs | 5.3 KB | 48 | 预编译只读 `json_schema.CompiledSchema` 严格校验 |
| `BenchWebKitRateLimitAndAudit` | 86.9 µs | 94.3 µs | 6.6 KB | 59 | 鉴权 + 有界双维度 `KeyedLimiter` + 脱敏审计记录 |

> **瓶颈说明**：在 `Lin 0.20.2` 下，`UuidV7Generator.Next()` 内 `Channel[Bool]` 加解锁约占 0.8 µs；同时 `grove.web@0.3.1` 在存在全局中间件时会按请求组合中间件闭包，因此完整安全链相对 0 中间件裸 `grove.web` 存在上述实测开销。所有基准均保持全量安全校验与 `b.Keep`，未做任何降安全调优。

## 已知限制（Known Limitations）

- 内置 `resilience.KeyedLimiter` 为单进程内存限流；多副本分布式部署时建议在业务层接入 Redis 等集中式限流器。
- `GenerateRoutesFromSnapshot` 为可选编译期 `std.gen` 辅助生成器；生成的静态注册代码与手写 `AddRoute` 共用同一套 `Build()` 安全门禁。
- 内置 `ErrorEnvelopeStyle.StandardRest` 与 `ErrorEnvelopeStyle.RuoYi` 两种错误信封；自定义成功响应结构可直接通过 `grove.web.Context` 输出。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
