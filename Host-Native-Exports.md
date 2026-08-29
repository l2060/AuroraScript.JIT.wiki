# 宿主原生导出

用源生成器把 C# Core 方法暴露为脚本全局对象，并在类型已证明时由编译器直调。

适用于 **4.0.0**。

[首页](Home) · [宿主集成](Host-Integration) · [.NET 宿主 API 参考](API-Host-Reference)

> [!IMPORTANT]
> 这与脚本 [`native func`](Native-Functions) 以及 [`BuiltInModules`](API-Host-BuiltInModules)（`fs` / `http`）不是同一概念。
> - **宿主原生导出**：C# 上的 `[AuroraNativeModule]` / `[AuroraNativeObject]` / `[AuroraExport]`，生成 Datum 适配器与编译器目录。
> - **`native func`**：脚本模块函数的显式 ABI。
> - **原生模块**：宿主启用的 `fs`、`http` 等包。

<details>
<summary>本页目录</summary>

- [何时使用](#何时使用)
- [声明全局对象](#声明全局对象)
- [可实例化的原生对象](#可实例化的原生对象)
- [Core 签名](#core-签名)
- [直调与适配器](#直调与适配器)
- [诊断](#诊断)
- [引擎内置](#引擎内置)
- [后续步骤](#后续步骤)

</details>

## 何时使用

当宿主全局应当是带类型化 Core 方法的 `ScriptObject`，而不是 `BondingFunction` 或普通 CLR 委托时使用本路径。

运行时可见性仍来自 `ScriptGlobal.Define`。生成器只负责适配器、构造函数和程序集目录特性。

## 声明全局对象

引用 `AuroraScript.JIT` 即会自动带上宿主源生成器（打在包内 `analyzers/dotnet/cs/`，没有独立的 Generators NuGet 包）。解决方案内引用 `AuroraScript` 工程时同样会挂上分析器。类型必须是命名空间内的 **public sealed partial** 顶层类，并派生自 `ScriptObject`。

```csharp
using AuroraScript.Hosting;
using AuroraScript.Runtime;
using AuroraScript.Runtime.Types;

[AuroraNativeModule("Stats")]
public sealed partial class StatsSupport : ScriptObject
{
    [AuroraExport("mean", MatchFailure.ReturnNaN)]
    public static double MeanCore(double a, double b) => (a + b) / 2D;

    [AuroraExport("echo", MatchFailure.Throw)]
    public static ScriptDatum EchoCore(ScriptDatum value) => value;
}
```

在 domain 或引擎全局上注册实例：

```csharp
global.Define("Stats", new StatsSupport(), writeable: false, enumerable: false);
```

若自行编写实例构造函数，必须调用 `RegisterAuroraExports()`；否则生成器会发出构造函数。不要手写 `[AuroraGeneratedExport]` / `[AuroraGeneratedConstant]`。

## 可实例化的原生对象

当宿主需要同一形状对象的多个实例时，用 `[AuroraNativeObject]`。类型必须是 sealed partial 类并派生自 `AuroraNativeObject`。原生字段保持 CLR 存储，方法由生成的属性重写分派；实例使用普通 `Object` 原型（`toString` 等），没有按类型划分的原生原型。

```csharp
[AuroraNativeObject("Vec2")]
public sealed partial class Vec2 : AuroraNativeObject
{
    [AuroraExport("x")] public double X;
    [AuroraExport("y")] public double Y;

    public Vec2(double x, double y)
    {
        X = x;
        Y = y;
    }

    [AuroraExport("length")]
    public double LengthCore() => Math.Sqrt((X * X) + (Y * Y));
}
```

注册生成的构造函数后，脚本即可构造并使用实例：

```csharp
Vec2.Register(global);
```

```as
var vec = new Vec2(3, 4);
return vec.length();
```

规则：

- 实例字段必须是 public 的 `double`、`int`、`bool` 或 `string`。
- 实例方法使用与 `[AuroraNativeModule]` 相同的 Core 签名，但没有 `thisObject` 参数。
- 手写构造函数无需特殊的 `base(...)` 调用；存在多个构造函数时用 `[AuroraExport]` 标记其中一个 public 构造函数。
- 不要把原生字段放进 HiddenClass 槽位；脚本额外添加的属性仍走普通对象路径。

编译期证明局部变量始终持有某一原生对象类型后，该局部以 CLR 类型存储（例如 `Vec2`），而不是 `ScriptDatum`。`new`、字段读写、`++`/`--`、`+=` 一类复合赋值以及方法调用直接绑定 CLR 构造函数、字段和方法（`newobj` / `ldfld` / `stfld` / `callvirt`），不再装箱拆箱。被闭包捕获的局部、被赋成无法证明类型的值，以及无法证明的接收者（例如函数参数）仍走动态属性协议。

## Core 签名

支持的参数与返回类型：

- `double`、`int`、`bool`、`string`
- `ScriptDatum`
- 任意 `ScriptObject` 子类（`ScriptArray`、packed array、`Path`、`Proxy`、`Regex`、`Date`、`HashMap`、`Error`、`ClosureFunction`、包装器）

可选隐式前缀，且只能按此顺序：

1. `ScriptContext ctx` — 不是脚本实参。
2. `ScriptObject thisObject` — 接收者；参数名必须为 `thisObject`。

允许尾部 C# 默认值。`params double[]` 与 `params ScriptDatum[]` 仅用于 Datum 适配器。

`public static readonly double` 字段可标 `[AuroraExport("PI")]`，成为脚本常量。未遮蔽读取发射 `ldsfld`，而不是装箱的 `ldc.r8`。

`[AuroraParam(MatchLevel.Exact)]` 或 `Strict` 收紧适配器强制转换。`MatchFailure` 控制不匹配行为：`Default` 对数值返回推断为 `NaN`，否则为 `null`；`Throw` 抛出 `AuroraRuntimeException`。

对象返回值通过 `ScriptDatum.WriteObject` / `FromObject` 保留原来的 `ValueKind`，因此 `Array`、`Date`、`Error` 不会塌成普通 object。

不支持：`async`、`Span`/`ref`/`out`/`in`、泛型方法、嵌套类型、record、空导出名、`params` 与 `[AuroraParam]` 同时使用、把 `ctx`/`thisObject` 放在脚本参数之后。

## 直调与适配器

参数类型已证明时，编译器直接调用 Core 方法。条件：

- 未遮蔽的全局接收者（`Math.abs(x)`，而不是 `var m = Math; m.abs(x)`）。
- 无 `params` 的 public Core 方法。
- 实参类型可证明兼容，含尾部可选默认值。
- 目录元数据存在。引擎程序集始终扫描。额外宿主程序集必须列入 `CompilerOptions.HostExportAssemblies`：

```csharp
var options = EngineOptions.Default.WithCompiler(compiler =>
    compiler.WithHostExportAssemblies(typeof(StatsSupport).Assembly));
```

`params` 导出、spread 实参、被遮蔽的全局以及未证明的实参类型走生成的 Datum 适配器。

## 诊断

| 代码 | 级别 | 含义 |
| --- | --- | --- |
| `AURORAEXP001` | Error | 无效的原生模块或原生对象声明 |
| `AURORAEXP002` | Error | 不支持的导出成员或签名 |
| `AURORAEXP003` | Error | 重复的脚本成员名 |
| `AURORAEXP004` | Warning | 显式实例构造函数必须调用 `RegisterAuroraExports()` |

## 引擎内置

引擎已用本路径定义 `Math` 和 `TDoc`。`JSON`、`console`、`HotPatch` 以及原型方法仍为 Bonding 实现。

`Math.max` / `Math.min` 使用 `params double[]`，因此始终走适配器；`Math.abs` 与 `Math.PI` 在未遮蔽且类型已证明时可直调或 `ldsfld`。

## 后续步骤

- [宿主集成](Host-Integration) — 引擎、resolver、domain 与 CLR 互操作。
- [AuroraNativeModuleAttribute](API-Host-AuroraNativeModuleAttribute) · [AuroraNativeObjectAttribute](API-Host-AuroraNativeObjectAttribute) · [AuroraExportAttribute](API-Host-AuroraExportAttribute)
- [Native 函数](Native-Functions) — 脚本侧 `native func`。
- MCP 资源：`aurora://docs/host-integration`、`aurora://schema/host-api`。
