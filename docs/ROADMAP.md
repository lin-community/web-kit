# web-kit Roadmap (`0.2.8`)

## 1. Current Baseline (`v0.2.8` · `Lin >= 0.22.0`)

- Pure-Lin (`0` `unsafe`, `0` FFI), zero-reflection enterprise application framework over `grove@0.9.0` and `smart-http@0.2.4+`.
- Verified `Lin 0.22.0` (`aarch64-macos`, `--opt speed`) microbenchmarks:
  - `BenchUuidV7Generate`: `253.6 ns` (`59 B / 1 alloc`)
  - `BenchBareGroveWebDispatchJson`: `2.5 us` (`1.6 KB / 13 allocs`)
  - `BenchWebKitDispatchAuthJson`: `6.2 us` (`2.7 KB / 25 allocs`)
  - `BenchWebKitDispatchValidatedBody`: `6.4 us` (`2.8 KB / 25 allocs`)
  - `BenchWebKitRateLimitAndAudit`: `6.9 us` (`3.0 KB / 27 allocs`)

## 2. Staged Evolution

| Stage | Focus | Key Deliverables | Upstream Prerequisites |
| :--- | :--- | :--- | :--- |
| **Stage 1 (Current `0.2.x`)** | Hardening & Ecosystem Lock Alignment | Zero-reflection `App.Build()` security gates, lock-free `/readyz`, `trustProxyHeaders = false` default, `StandardRest` & `RuoYi` error envelopes, `smart-http` SPA mounting. | `grove >= 0.8.2`, `smart-http ^0.2.0`, `json-schema >= 0.1.2`, `resilience >= 0.1.0` |
| **Stage 2 (`0.3.x`)** | Hot-Path Allocation Reduction & Governance | Reduce per-request middleware closure allocations (`grove.web` flat chain), add optional distributed rate-limit store adapter trait, expand `std.gen` route/schema codegen diagnostics. | `grove.web` zero-alloc middleware composition, `service` telemetry hooks |
| **Stage 3 (`1.0-rc`)** | Pre-1.0 Contract Freeze | Freeze `App`, `RouteSpec`, `BootSecurityOptions`, `Principal`, and `TestClient` public API (`semver-check 0 breaking`), publish multi-hour `x86_64-linux` soak & fuzz reports. | `Lin 1.0` stdlib freeze, `smart-http` & `grove` `1.0-rc` |

## 3. Honest Grade Exit Criteria (C -> B -> A -> S)

- **Grade C (Baseline)**: Compiles with `0` warnings under `lin check --deny-warnings --include-tests .`, passes unit tests.
- **Grade B (Hardened)**: Fail-closed `App.Build()` security gates, adversarial security test suite (`web_kit_security_adversarial_test.lin`), `/readyz` lock-free probes, zero `unsafe`/FFI, UTF-8 LF.
- **Grade A (Production-Ready)**: All non-test `.lin <= 600L`, `0 Channel[Bool](1)`, `fmt`/`check`/`test` (def + `--opt speed` + `--race`) + `semver-check 0 breaking` + `publish --dry-run` PASS, real `Lin 0.22.0` `@Bench` baselines, and complete Tier 2 docs (`README*.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `llms.txt`).
- **Grade S (Flagship Hardened)**: Sustained concurrent stress & fault-injection soak (`>= 60s` local + recommended 24h `x86_64-linux` soak) covering auth floods, malformed JSON/headers, rate-limit eviction, and `/readyz` degradation with `0` leaks/panics.
