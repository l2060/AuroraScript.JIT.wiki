# ClrType

已注册 CLR 类型的脚本可见包装器。

命名空间：`AuroraScript.Runtime.Interop`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClrType` 是 CLR 类型在别名下注册后脚本看到的描述符。它携带注册时选择的访问策略，因此构造和静态成员访问遵循宿主提供的 [TypeAccess](API-Host-TypeAccess) 值。

> [!NOTE]
> 宿主通过 `EngineOptions.WithRuntime` 调用 `RuntimeOptionsBuilder.RegisterCLRType` 配置 CLR 类型，然后通过 [ClrTypeRegistry](API-Host-ClrTypeRegistry).`TryGetClrType` 获取描述符。

## 快速参考

`ClrType` 的最小用法。

```csharp
var options = EngineOptions.Default.WithRuntime(runtime =>
{
    runtime.RegisterCLRType<DateTime>("HostDate", TypeAccess.Constructor);
});
var engine = new AuroraEngine(options);

if (engine.ClrRegistry.TryGetClrType("HostDate", out var type))
{
    Console.WriteLine(type);
}
```

## 方法

### `Construct`

```csharp
void Construct(ScriptContext ctx, Span<ScriptDatum> args, ref ScriptDatum result)
```

在允许构造函数访问时构造 CLR 实例。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `ctx` | `ScriptContext` | 是 | 活动的脚本执行上下文。 |
| `args` | `Span<ScriptDatum>` | 是 | 构造函数参数。 |
| `result` | `ref ScriptDatum` | 是 | 接收构造实例的槽。 |

**返回值**

无。构造的实例写入 `result`。

**行为**

构造需要在注册时使用 `TypeAccess.Constructor` 或 `TypeAccess.All`；运行时通常在脚本代码中的 `new` 时调用此方法。

```csharp
var options = EngineOptions.Default.WithRuntime(runtime =>
{
    runtime.RegisterCLRType<HostCalculator>("Calculator", TypeAccess.Constructor);
});
var engine = new AuroraEngine(options);

if (engine.ClrRegistry.TryGetClrType("Calculator", out var descriptor))
{
    var instance = ScriptDatum.Null;
    descriptor.Construct(context, Span<ScriptDatum>.Empty, ref instance);
}
```
