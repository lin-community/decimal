# decimal

Pure-Lin, zero-dependency arbitrary-precision `BigInt` and financial-grade `Decimal` arithmetic library.

纯 Lin 零依赖任意精度 `BigInt` 与金融级 `Decimal` 算术库。

English | [简体中文](README.zh-CN.md)

---

## English

### Features

- **Base-10^9 `U32` limb `BigInt`**: little-endian limb representation (`limbs[0]` is least significant; every limb is in `[0, 999_999_999]`), signed normalization (`-1 / 0 / 1`), and `@NoGC` limb kernels (`LimbAddInto`, `LimbSubInto`, `LimbMulInto`, `LimbMulSmallInto`, `LimbDivSmallInto`, `LimbMulPow10Into`, Knuth Algorithm D `LimbDivKnuthCore`).
- **`I64`/`U64` fast path + differential verification**: 1~2-limb coefficients use an overflow-checked `U64` fast path for `Add`/`Sub`/`Mul`/`Cmp`/`Round`, with automatic fallback to the generic multi-limb path. `TestDiffFastPathVsMultiLimb` compares both paths over 500 seeded boundary cases (1/2/3-limb, positive/negative, mixed scales).
- **Financial `Decimal`**: `coeff * 10^-scale` preserving trailing zeros (`1.2300` stays `1.2300` until `Normalize()`), plain decimal formatting, exact parsing of signs/decimals/scientific notation, and explicit `DecimalContext` precision/rounding.
- **7 IEEE / financial rounding modes**: `HalfEven` (banker's default), `HalfUp`, `HalfDown`, `Up`, `Down`, `Ceiling`, `Floor`.
- **Budgeted limits & safety**: `DecimalLimits.Default()` (`maxDigits = 10000`, `maxScale = 10000`, `maxExponent = 100000`, `maxPowExp = 10000`) and `DecimalContext.Default()` (`precision = 28`, `HalfEven`). Huge exponents (`Parse("1e999999999")`), oversized mantissas, oversized powers (`Pow(2, 1000000)`) and division by zero are rejected before unbounded allocation with structured `DecimalError`.
- **Pure Lin, zero dependencies**: only `core.*` / `std.*`; no FFI (`std.ffi`/`core.ffi`/`@Extern`/`@Link`), no external libraries, no global mutable caches, and all hot-path `fixed`/`unsafe` pointer blocks are isolated with explicit `// SAFETY:` comments (enforced in CI). Works on all targets including `wasm32-wasi` and `js-none`.

### Quick Start

```lin
import decimal

fun Example() {
	// Default context: 28 significant digits, HalfEven rounding.
	let a = decimal.Decimal.Parse("0.1") ?? decimal.Decimal.Zero()
	let b = decimal.Decimal.Parse("0.2") ?? decimal.Decimal.Zero()
	match a.Add(b) {
		.Ok(sum) => Println("0.1 + 0.2 = " + sum.ToString()) // 0.3
		.Err(e) => Println("error: " + e.ToString())
	}

	// Precision / rounding control.
	let ctx = decimal.DecimalContext.New(28, .HalfEven)
	let third = match decimal.Decimal.One().DivWith(decimal.Decimal.FromI64(3), ctx) {
		.Ok(v) => v
		.Err(e) => decimal.Decimal.Zero()
	}
	Println(third.ToString()) // 0.3333333333333333333333333333

	// Exact integer boundary conversion.
	match decimal.Decimal.Parse("-9223372036854775808") {
		.Ok(v) => match v.ToI64Checked() {
			.Ok(i) => Println(i.ToString())
			.Err(e) => Println("conversion: " + e.ToString())
		}
		.Err(e) => Println("parse: " + e.ToString())
	}

	// BigInt arbitrary precision.
	let big = decimal.BigInt.Parse("999999999999999999") ?? decimal.BigInt.Zero()
	Println(big.Mul(big).ToString()) // 999999999999999998000000000000000001
}
```

### Public API

- `errors.lin`: `DecimalErrorKind { InvalidSyntax; DivisionByZero; Overflow; LimitExceeded; InvalidScale }`, `DecimalError`.
- `limits.lin`: `DecimalLimits` (`Default`), `RoundingMode`, `DecimalContext` (`Default`, `New`, `WithLimits`).
- `limbs.lin`: `@NoGC` Base-10^9 limb kernels and `LimbDivModAbs` (`@NoGC` + Knuth Algorithm D normalization).
- `bigint.lin`: `BigInt` — `Zero`, `One`, `FromI64`, `FromU64`, `Parse` / `ParseWith`, `ToString`, `AppendTo`, `Add`, `Sub`, `Mul`, `MulPow10`, `Div`, `Rem`, `DivRem`, `DivSmall`, `DivRemSmall`, `Pow` / `PowWith`, `Gcd`, `SqrtFloor`, `Cmp` / `CompareI64`, `Abs`, `Neg`, `DigitCount`, `ToU64Checked`, `ToI64Checked`.
- `decimal.lin`: `Decimal` — `Zero`, `One`, `FromI64`, `FromMantissaScale`, `Parse` / `ParseWith`, `ParseSlice` / `ParseSliceWith` / `ParseSliceInto`, `ToString`, `AppendTo`, `FormatInto`, `Cmp` / `CompareI64` / `CmpGeneric`, `Add` / `AddInto` / `AddGeneric`, `Sub` / `SubInto` / `SubGeneric`, `Mul` / `MulInto` / `MulGeneric`, `Abs`, `Neg`, `Equals`, `IsZero`; plus `AddGeneric`/`SubGeneric`/`MulGeneric` as differential reference paths.
- `decimal_math.lin`: `Decimal` — `Div` / `DivWith` / `DivInto`, `DivRem`, `Rem`, `Pow` / `PowWith`, `Sqrt` / `SqrtWith`, `Round` / `RoundWith`, `Quantize` / `QuantizeWith`, `Normalize`, `ToFixed` / `ToFixedWith`, `ToI64Checked`, `ToF64`.

### Performance Baselines

Measured on Apple Silicon (`aarch64-macos`) with official `Lin 0.22.0-rc.1`:

```bash
lin bench --opt speed --samples 5 --time 300ms .
```

| Benchmark | `0.2.2` Baseline | `0.2.3` Optimized | Speedup | Allocs (`0.2.3`) | Python C `_decimal` / `int` ref |
|---|---:|---:|---:|---:|---:|
| `BenchBigIntMul1000Digits` | 27.8 us (923 B / 2) | **9.8 us** | **2.84×** | 939 B / 2 | 4.62 us |
| `BenchDecimalDiv28Digits` | 1.7 us (465 B / 14) | **452.3 ns** | **3.76×** | **63 B / 2** (-86% allocs) | 97.3 ns |
| `BenchDecimalDiv28DigitsInto` | 1.7 us *(vs `DivWith`)* | **255.3 ns** | **6.66×** | **0 B / 0** | 97.3 ns |
| `BenchDecimalAddSmall` | 279.2 ns (64 B / 2) | **256.8 ns** | **1.09×** | 64 B / 2 | 75.9 ns |
| `BenchDecimalAddSmallInto` | 279.2 ns *(vs `Add`)* | **42.3 ns** | **6.60×** | **0 B / 0** | 75.9 ns |
| `BenchDecimalMulSmall` | 240.8 ns (64 B / 2) | 252.0 ns *(alloc-bound)* | ~1.0× | 64 B / 2 | 77.6 ns |
| `BenchDecimalMulSmallInto` | 240.8 ns *(vs `Mul`)* | **32.6 ns** | **7.39×** | **0 B / 0** | 77.6 ns |
| `BenchDecimalParse` | 334.7 ns (72 B / 2) | **291.8 ns** | **1.15×** | 64 B / 2 | 82.2 ns |
| `BenchDecimalParseInto` | 334.7 ns *(vs `Parse`)* | **82.3 ns** | **4.07×** | **0 B / 0** | 82.2 ns |
| `BenchDecimalFormatInto` | — | **52.3 ns** | — | **0 B / 0** | — |

Notes (honest bottleneck analysis): on `0.22.0-rc.1`, allocating a fresh GC-backed `List[U32]` (list header + backing array = 2 allocs) costs ~185–200 ns, so value-returning `Add`/`Mul`/`Parse` are allocation-bound while the arithmetic/parsing itself is 30–80 ns (exposed directly by the zero-alloc `*Into` / `FormatInto` APIs, which beat CPython's C `_decimal` on `AddInto` and `MulInto` and match it on `ParseInto`). `DivWith` now runs on a 16-limb stack buffer (14 -> 2 allocs), and `LimbMulInto` pre-packs base-`10^18` super-limbs with split `(accLo, accHi)` 64-bit accumulators.

### Validation Coverage

- **Financial / RFC vectors**: `0.1 + 0.2 == 0.3`; trailing-zero preservation; scientific notation (`1.23e-4`, `+0.000`, `-0.00`); all 7 rounding modes on `2.5 / 3.5 / -2.5 / -3.5`; `Sqrt` 50-digit reference vectors (2, 3, 10, 0.0004, 123456789.987654321); `DivRem` invariants; `ToI64Checked` exact boundaries.
- **Fast path vs multi-limb differential**: 500 seeded mixed-scale 1/2/3-limb cases across `Add`, `Sub`, `Mul`, `Cmp`, plus `ToString`/`Parse` round-trip.
- **Adversarial matrix**: `Parse("1e999999999")`, `Parse("1e-999999999")`, 10,001-digit inputs, `Pow(10, 9999999)`, `Pow(2, 1000000)`, null/whitespace/multi-dot/non-ASCII syntax, division by `0` / `0.000`, scale and exponent limit boundaries (`limit` passes, `limit + 1` fails), and random 300-case multi-limb BigInt division invariants.
- **Stress & concurrency**: 100,000-transaction ledger with fee rounding and exact total-balance conservation (~0.75–1.0s); 2,000-digit × 2,000-digit `BigInt` multiply/divide round-trip with exact and non-exact remainders; 8-coroutine concurrent parse/add/mul/round/div test passes `$LIN test --no-cache --race .`.

### Known Limitations

- No transcendental functions (`Sin`, `Cos`, `Exp`, `Log`) in `0.1.0`; only integer powers (`Pow`), `Sqrt`, and exact arithmetic are provided.
- No implicit precision truncation on `Add` / `Sub` / `Mul` / `DivRem`; only `Div` / `DivWith` / `Sqrt` / `Pow` with negative exponents round to `DecimalContext.precision` significant digits.
- No `NaN` / `Infinity` values: such literals are rejected as `.InvalidSyntax`.
- Scale is bounded by `maxScale` (default 10,000); `ToString` prints plain fixed notation, never scientific notation, and may be long for extreme scales/exponents.
- Parsing accepts only ASCII digits, optional leading sign, at most one `.` and optional `e`/`E` exponent; whitespace, underscores, commas, radix prefixes and non-ASCII digits are rejected.
- `Round`/`Quantize`/`ToFixed` use default `HalfEven`; use `*With` variants for explicit rounding modes. Target scale arguments outside `[-maxScale, maxScale]` return `.InvalidScale`.
- `ToI64Checked` treats any non-zero fractional part as `.Overflow` (it never silently truncates).
- `Decimal` tracks `BigInt` coefficients in `List[U32]` limbs; value-returning operations allocate a fresh limb list, while hot loops can reuse an existing destination via `AddInto`, `SubInto`, `MulInto`, `DivInto`, `ParseSliceInto`, `FormatInto`, and `AppendTo` (`0 B / 0 allocs`).

### Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)

---

## 简体中文

### 特性

- **Base-10^9 `U32` limb `BigInt`**：小端 limb 表示（`limbs[0]` 为最低位，每个 limb 范围 `[0, 999_999_999]`），符号规范化（`-1 / 0 / 1`），并提供 `@NoGC` limb 内核（`LimbAddInto`、`LimbSubInto`、`LimbMulInto`、`LimbMulSmallInto`、`LimbDivSmallInto`、`LimbMulPow10Into` 及 Knuth Algorithm D `LimbDivKnuthCore`）。
- **`I64`/`U64` 快路径 + 差分对拍**：1~2 limb 系数在 `Add`/`Sub`/`Mul`/`Cmp`/`Round` 中优先走带溢出检查的 `U64` 快路径，溢出或不适用时自动回退到通用多 limb 路径。`TestDiffFastPathVsMultiLimb` 用确定性种子生成 500 组跨 1/2/3 limb 的正负混合 scale 用例逐位对拍。
- **金融级 `Decimal`**：`coeff * 10^-scale`，保留尾随零（`1.2300` 在 `Normalize()` 前保持 `1.2300`），普通十进制输出，支持符号/小数点/科学计数法解析，并显式提供 `DecimalContext` 精度与舍入模式。
- **7 种 IEEE/金融舍入模式**：`HalfEven`（银行家舍入，默认）、`HalfUp`、`HalfDown`、`Up`、`Down`、`Ceiling`、`Floor`。
- **预算上限与安全**：`DecimalLimits.Default()`（`maxDigits = 10000`、`maxScale = 10000`、`maxExponent = 100000`、`maxPowExp = 10000`）与 `DecimalContext.Default()`（`precision = 28`、`HalfEven`）。`Parse("1e999999999")`、超大尾数、`Pow(2, 1000000)` 与除零均在无界分配前以结构化 `DecimalError` 拦截。
- **纯 Lin、零依赖、零 unsafe**：仅使用 `core.*` / `std.*`（`std.strings` / `std.testing` 辅助），无 FFI、无第三方库、无 `unsafe` 块、无全局可变缓存，支持全目标（含 wasm32 / JS，不依赖 OS 或网络）。

### 快速示例

```lin
import decimal

fun Example() {
	// 默认上下文：28 位有效数字，HalfEven 舍入。
	let a = decimal.Decimal.Parse("0.1") ?? decimal.Decimal.Zero()
	let b = decimal.Decimal.Parse("0.2") ?? decimal.Decimal.Zero()
	match a.Add(b) {
		.Ok(sum) => Println("0.1 + 0.2 = " + sum.ToString()) // 0.3
		.Err(e) => Println("错误: " + e.ToString())
	}

	// 精度与舍入控制。
	let ctx = decimal.DecimalContext.New(28, .HalfEven)
	let third = match decimal.Decimal.One().DivWith(decimal.Decimal.FromI64(3), ctx) {
		.Ok(v) => v
		.Err(e) => decimal.Decimal.Zero()
	}
	Println(third.ToString()) // 0.3333333333333333333333333333

	// 精确整数边界转换。
	match decimal.Decimal.Parse("-9223372036854775808") {
		.Ok(v) => match v.ToI64Checked() {
			.Ok(i) => Println(i.ToString())
			.Err(e) => Println("转换失败: " + e.ToString())
		}
		.Err(e) => Println("解析失败: " + e.ToString())
	}

	// BigInt 任意精度。
	let big = decimal.BigInt.Parse("999999999999999999") ?? decimal.BigInt.Zero()
	Println(big.Mul(big).ToString()) // 999999999999999998000000000000000001
}
```

### 公开 API

- `errors.lin`：`DecimalErrorKind { InvalidSyntax; DivisionByZero; Overflow; LimitExceeded; InvalidScale }`、`DecimalError`。
- `limits.lin`：`DecimalLimits`（`Default`）、`RoundingMode`、`DecimalContext`（`Default`、`New`、`WithLimits`）。
- `limbs.lin`：`@NoGC` Base-10^9 limb 算术内核与 `LimbDivModAbs`（`@NoGC` + Knuth Algorithm D 规格化）。
- `bigint.lin`：`BigInt` — `Zero`、`One`、`FromI64`、`FromU64`、`Parse` / `ParseWith`、`ToString`、`Add`、`Sub`、`Mul`、`MulPow10`、`Div`、`Rem`、`DivRem`、`DivSmall`、`DivRemSmall`、`Pow` / `PowWith`、`Gcd`、`SqrtFloor`、`Cmp` / `CompareI64`、`Abs`、`Neg`、`DigitCount`、`ToU64Checked`、`ToI64Checked`。
- `decimal.lin`：`Decimal` — `Zero`、`One`、`FromI64`、`FromMantissaScale`、`Parse` / `ParseWith`、`ToString`、`Cmp` / `CompareI64` / `CmpGeneric`、`Add` / `AddGeneric`、`Sub` / `SubGeneric`、`Mul` / `MulGeneric`、`Abs`、`Neg`、`Equals`、`IsZero`。
- `decimal_math.lin`：`Decimal` — `Div` / `DivWith`、`DivRem`、`Rem`、`Pow` / `PowWith`、`Sqrt` / `SqrtWith`、`Round` / `RoundWith`、`Quantize` / `QuantizeWith`、`Normalize`、`ToFixed` / `ToFixedWith`、`ToI64Checked`、`ToF64`。

### 性能基线（Performance Baselines）

使用隔离官方 `Lin 0.20.2` 工具链在 `aarch64-macos` 实测：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准 | 中位数 | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchDecimalAddSmall` | 1.0 µs | 5.1% | 64 B | 2 |
| `BenchDecimalMulSmall` | 1.1 µs | 6.3% | 64 B | 2 |
| `BenchDecimalParse` | 1.4 µs | 1.1% | 72 B | 2 |
| `BenchDecimalDiv28Digits` | 7.2 µs | 4.1% | 467 B | 14 |
| `BenchBigIntMul1000Digits` | 161.3 µs | 3.4% | 935 B | 2 |

说明（真实瓶颈，不做压测特判）：在 `0.20.2` 上单次 GC `List` 分配约 `0.45–0.9 µs`，故 1~2 limb 快路径（2 次分配：列表头 + 底层缓冲）受分配制约约 1.1 µs，纯算术部分低于 1 µs；`DivWith` 对 `10^drop <= 10^9` 使用标量除数路径，将分配从 26 降至 14 次/op；`BenchBigIntMul1000Digits` 使用 `@NoGC` schoolbook 乘法内核，仅 2 次分配（输入预解析，结果经 `b.Keep` 消费）。所有基准均在 8（或 4）组确定性样本间轮转。

### 验证覆盖（Validation Coverage）

- **金融 / 标准向量**：`0.1 + 0.2 == 0.3`；保留尾随零；科学计数法（`1.23e-4`、`+0.000`、`-0.00`）；7 种舍入模式在 `2.5 / 3.5 / -2.5 / -3.5` 全组合；`Sqrt` 50 位精度对照（2、3、10、0.0004、123456789.987654321）；`DivRem` 恒等式；`ToI64Checked` 精确边界。
- **快路径差分对拍**：确定性 500 组跨 1/2/3 limb、正负混合 scale 的 `Add`/`Sub`/`Mul`/`Cmp` 快路径 vs 通用路径逐位一致，并验证 `ToString`/`Parse` 往返。
- **对抗测试矩阵**：`Parse("1e999999999")`、`Parse("1e-999999999")`、10001 位输入、`Pow(10, 9999999)`、`Pow(2, 1000000)`、空串/空白/多小数点/非 ASCII 语法、除 `0` / `0.000`、scale/exponent 阈值双侧夹逼（`limit` 通过、`limit + 1` 失败），以及 300 组随机多 limb BigInt 除法不变量。
- **压测与并发**：100,000 笔带费率舍入的账本压力测试（总余额精确守恒，约 0.75s）；2,000 位 × 2,000 位 `BigInt` 乘除回验（含精确与非精确余数）；8 协程并发解析/加乘/舍入/除法测试通过 `lin test --no-cache --race .`。

### 已知限制（Known Limitations）

- `0.1.0` 不提供超越函数（`Sin`、`Cos`、`Exp`、`Log`），仅支持整数幂（`Pow`）、`Sqrt` 与精确四则/余数运算。
- `Add` / `Sub` / `Mul` / `DivRem` 不做隐式精度截断；只有 `Div` / `DivWith` / `Sqrt` 及负指数幂按 `DecimalContext.precision` 有效数字舍入。
- 不支持 `NaN` / `Infinity` 值，相关字面量直接返回 `.InvalidSyntax`。
- `scale` 受 `maxScale`（默认 10,000）限制；`ToString` 始终输出普通定点十进制而非科学计数法，极端 scale/exponent 下字符串可能较长。
- 解析仅接受 ASCII 数字、可选前导符号、最多一个小数点与可选 `e`/`E` 指数；空白、下划线、逗号、进制前缀与非 ASCII 数字均拒收。
- `Round` / `Quantize` / `ToFixed` 默认使用 `HalfEven`，需显式舍入模式时使用 `*With` 变体；目标 scale 超出 `[-maxScale, maxScale]` 返回 `.InvalidScale`。
- `ToI64Checked` 将任何非零小数部分视为 `.Overflow`（绝不静默截断）。
- `Decimal` 以 `List[U32]` limb 存储 `BigInt` 系数，小运算每次分配一个 GC 支撑的 limb 列表；未使用全局可变缓冲或 `unsafe` 优化。

### 本地开发检查

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
