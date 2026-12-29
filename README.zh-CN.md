# decimal

纯 Lin、零依赖的任意精度 `BigInt` 与金融级 `Decimal` 算术库。

Pure-Lin, zero-dependency arbitrary-precision `BigInt` and financial-grade `Decimal` arithmetic library.

[English](README.md) | 简体中文

---

## 简体中文

### 特性

- **Base-10^9 `U32` limb `BigInt`**：小端 limb 数组（`limbs[0]` 为最低位，每 limb 范围 `[0, 999_999_999]`），符号规范化（`-1 / 0 / 1`），核心加减乘除/小除数/十幂缩放/Knuth Algorithm D 长除均抽离为 `@NoGC` limb 内核。
- **`I64`/`U64` 快路径与强制差分对拍**：常见 1~2 limb（≤18 位）金融金额走带溢出检查的 `U64` 快路径，溢出或 3 limb 以上自动回退通用多 limb 路径；`TestDiffFastPathVsMultiLimb` 使用确定性种子生成 500 组跨 1/2/3 limb、正负混合 scale 用例，逐位对拍 `Add`/`Sub`/`Mul`/`Cmp` 及 `ToString`/`Parse` 往返。
- **金融级 `Decimal`**：值 = `coeff * 10^-scale`，保留尾随零（`1.2300` 在 `Normalize()` 前保持 `1.2300`）；支持普通十进制输出、符号/小数点/科学计数法解析、`Abs`/`Neg`/`Cmp`/`Equals`。
- **7 种 IEEE/金融舍入模式**：`HalfEven`（银行家舍入，默认）、`HalfUp`、`HalfDown`、`Up`、`Down`、`Ceiling`、`Floor`；`Round`/`Quantize`/`ToFixed` 与 `DivWith`/`SqrtWith`/`PowWith` 全部遵循该模式。
- **预算与安全上限**：`DecimalLimits.Default()`（`maxDigits = 10000`、`maxScale = 10000`、`maxExponent = 100000`、`maxPowExp = 10000`）；`DecimalContext.Default()`（`precision = 28`、`HalfEven`）。`Parse("1e999999999")`、`Parse("1e-999999999")`、`Pow(10, 9999999)`、`Pow(2, 1000000)`、除零、超长尾数/指数均在无界分配前返回结构化 `DecimalError`。
- **纯 Lin、零依赖**：仅使用 `core.*` / `std.*`；无 `std.ffi`/`core.ffi`/`@Extern`/`@Link`、无外部依赖、无全局可变缓存、无自旋原子锁；热路径中隔离使用的 `fixed`/`unsafe` 均附显式 `// SAFETY:` 注释（CI 强制校验）；全目标可编译（含 `wasm32-wasi` / `js-none`）。

### 快速示例

```lin
import decimal

fun Example() {
	let a = decimal.Decimal.Parse("0.1") ?? decimal.Decimal.Zero()
	let b = decimal.Decimal.Parse("0.2") ?? decimal.Decimal.Zero()
	match a.Add(b) {
		.Ok(sum) => Println("0.1 + 0.2 = " + sum.ToString()) // 0.3
		.Err(e) => Println("错误: " + e.ToString())
	}

	let ctx = decimal.DecimalContext.New(28, .HalfEven)
	let third = match decimal.Decimal.One().DivWith(decimal.Decimal.FromI64(3), ctx) {
		.Ok(v) => v
		.Err(e) => decimal.Decimal.Zero()
	}
	Println(third.ToString()) // 0.3333333333333333333333333333

	match decimal.Decimal.Parse("-9223372036854775808") {
		.Ok(v) => match v.ToI64Checked() {
			.Ok(i) => Println(i.ToString())
			.Err(e) => Println("转换失败: " + e.ToString())
		}
		.Err(e) => Println("解析失败: " + e.ToString())
	}

	let big = decimal.BigInt.Parse("999999999999999999") ?? decimal.BigInt.Zero()
	Println(big.Mul(big).ToString()) // 999999999999999998000000000000000001
}
```

### 公开 API 概览

- `errors.lin`：`DecimalErrorKind { InvalidSyntax; DivisionByZero; Overflow; LimitExceeded; InvalidScale }`、`DecimalError`。
- `limits.lin`：`DecimalLimits`（`Default`、`IsValid`）、`RoundingMode`、`DecimalContext`（`Default`、`New`、`WithLimits`）。
- `limbs.lin`：`@NoGC` limb 内核（`LimbAddInto`、`LimbSubInto`、`LimbMulInto`、`LimbMulSmallInto`、`LimbDivSmallInto`、`LimbMulPow10Into`、`LimbDivKnuthCore`）与 `LimbDivModAbs`。
- `bigint.lin`：`BigInt` — `Zero`、`One`、`FromI64`、`FromU64`、`Parse`/`ParseWith`、`ToString`、`AppendTo`、`Add`、`Sub`、`Mul`、`MulPow10`、`Div`、`Rem`、`DivRem`、`DivSmall`、`DivRemSmall`、`Pow`/`PowWith`、`Gcd`、`SqrtFloor`、`Cmp`/`CompareI64`、`Abs`、`Neg`、`DigitCount`、`ToU64Checked`、`ToI64Checked`。
- `decimal.lin`：`Decimal` — `Zero`、`One`、`FromI64`、`FromMantissaScale`、`Parse`/`ParseWith`、`ParseSlice`/`ParseSliceWith`/`ParseSliceInto`、`ToString`、`AppendTo`、`FormatInto`、`Cmp`/`CompareI64`/`CmpGeneric`、`Add`/`AddInto`/`AddGeneric`、`Sub`/`SubInto`/`SubGeneric`、`Mul`/`MulInto`/`MulGeneric`、`Abs`、`Neg`、`Equals`、`IsZero`。
- `decimal_math.lin`：`Decimal` — `Div`/`DivWith`/`DivInto`、`DivRem`、`Rem`、`Pow`/`PowWith`、`Sqrt`/`SqrtWith`、`Round`/`RoundWith`、`Quantize`/`QuantizeWith`、`Normalize`、`ToFixed`/`ToFixedWith`、`ToI64Checked`、`ToF64`。

### 性能基线（Performance Baselines）

使用官方 `Lin 0.22.0-rc.1` 在 Apple Silicon（`aarch64-macos`）实测：

```bash
lin bench --opt speed --samples 5 --time 300ms .
```

| 基准 | `0.2.2` 基线 | `0.2.3` 优化后 | 加速比 | 分配（`0.2.3`） | Python C `_decimal` / `int` 参考 |
|---|---:|---:|---:|---:|---:|
| `BenchBigIntMul1000Digits` | 27.8 us (923 B / 2) | **9.8 us** | **2.84×** | 939 B / 2 | 4.62 us |
| `BenchDecimalDiv28Digits` | 1.7 us (465 B / 14) | **452.3 ns** | **3.76×** | **63 B / 2**（分配 -86%） | 97.3 ns |
| `BenchDecimalDiv28DigitsInto` | 1.7 us *（对比 `DivWith`）* | **255.3 ns** | **6.66×** | **0 B / 0** | 97.3 ns |
| `BenchDecimalAddSmall` | 279.2 ns (64 B / 2) | **256.8 ns** | **1.09×** | 64 B / 2 | 75.9 ns |
| `BenchDecimalAddSmallInto` | 279.2 ns *（对比 `Add`）* | **42.3 ns** | **6.60×** | **0 B / 0** | 75.9 ns |
| `BenchDecimalMulSmall` | 240.8 ns (64 B / 2) | 252.0 ns *（受分配限制）* | ~1.0× | 64 B / 2 | 77.6 ns |
| `BenchDecimalMulSmallInto` | 240.8 ns *（对比 `Mul`）* | **32.6 ns** | **7.39×** | **0 B / 0** | 77.6 ns |
| `BenchDecimalParse` | 334.7 ns (72 B / 2) | **291.8 ns** | **1.15×** | 64 B / 2 | 82.2 ns |
| `BenchDecimalParseInto` | 334.7 ns *（对比 `Parse`）* | **82.3 ns** | **4.07×** | **0 B / 0** | 82.2 ns |
| `BenchDecimalFormatInto` | — | **52.3 ns** | — | **0 B / 0** | — |

说明（如实记录实测瓶颈）：`0.22.0-rc.1` 下新建一个 GC `List[U32]`（头 + 底层数组 = 2 次分配）约耗时 185–200 ns，因此返回值版本 `Add`/`Mul`/`Parse` 受分配限制，而实际算术/解析内核仅 30–80 ns（可通过零分配 `*Into` / `FormatInto` API 直接释放，`AddInto`/`MulInto` 快于 CPython C `_decimal`，`ParseInto` 持平）。`DivWith` 改为 16-limb 栈上计算（分配 14 -> 2），`LimbMulInto` 采用栈预打包 base-`10^18` 超级 limb 与拆分 `(accLo, accHi)` 64 位累加器。

### 验证覆盖与压测

- **金融 / 标准向量**：`0.1 + 0.2 == 0.3`；尾随零保持；科学计数法 `1.23e-4`、`+0.000`、`-0.00` 规范化；7 种舍入模式覆盖 `2.5 / 3.5 / -2.5 / -3.5`；`Sqrt` 50 位精度对照（2、3、10、0.0004、123456789.987654321 等）；`DivRem` 恒等式 `a == q*b + r && |r| < |b|`；`ToI64Checked` 对 `I64.MIN / I64.MAX` 及 ±1 精确判定。
- **对抗测试**：`Parse("1e999999999")`、`Parse("1e-999999999")`、10001 位输入、`Pow(10, 9999999)`、`Pow(2, 1000000)` 均在分配前返回 `.LimitExceeded`；除 `0` / `0.000` 返回 `.DivisionByZero`；前导/尾随/嵌入空白、多小数点、非 ASCII 数字、NaN/Inf/下划线/逗号均返回 `.InvalidSyntax`；自定义 limits 做 `limit` 通过与 `limit + 1` 拒收双侧夹逼。
- **差分与随机除法**：500 组快路径 vs 通用多 limb 对拍；300 组随机多 limb `BigInt` 除法不变量验证。
- **压测与并发**：`TestStressLedger100kConservation` 100,000 笔带手续费舍入的账本转账，总余额守恒零误差（实测约 0.75–1.0s）；`TestStressBigInt2000DigitsMulDiv` 两个 2,000 位大数乘除回验（精确/非精确余数）；`TestConcurrentDecimalOpsRace` 8 协程并发解析/算术/舍入/除法，`lin test --no-cache --race .` 连续通过。

### 已知限制（Known Limitations）

- `0.1.0` 不提供超越函数（`Sin`/`Cos`/`Exp`/`Log`），仅提供整数幂 `Pow`、`Sqrt` 及精确算术。
- `Add` / `Sub` / `Mul` / `DivRem` 不做隐式精度截断；仅 `Div` / `DivWith` / `Sqrt` 与负指数 `Pow` 按 `DecimalContext.precision` 舍入。
- 不支持 `NaN` / `Infinity`（相关输入报 `.InvalidSyntax`）。
- `scale` 受 `maxScale`（默认 10,000）限制；`ToString` 始终输出普通定点十进制而非科学计数法，极端 scale/exponent 字符串可能较长。
- 解析仅接受 ASCII 数字、可选前导 `+`/`-`、最多一个 `.` 与可选 `e`/`E` 指数；空白、下划线、逗号、进制前缀、非 ASCII 数字均拒收。
- `Round`/`Quantize`/`ToFixed` 默认 `HalfEven`，需要其他模式请用 `*With`；目标 scale 超出 `[-maxScale, maxScale]` 返回 `.InvalidScale`。
- `ToI64Checked` 对任何非零小数部分返回 `.Overflow`（不做静默截断）。
- `Decimal` 以 `List[U32]` limb 存储 `BigInt` 系数，返回值 API 会分配新 limb 列表；热循环可使用 `AddInto`、`SubInto`、`MulInto`、`DivInto`、`ParseSliceInto`、`FormatInto` 与 `AppendTo` 复用目标缓冲实现 `0 B / 0 allocs`。
- 并发测试将 8 协程测试置于分配密集型测试之前执行，以保持 `--race` 稳定性。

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
