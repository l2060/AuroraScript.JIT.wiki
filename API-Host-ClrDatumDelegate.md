# ClrDatumDelegate

直接操作 `ScriptDatum` 值的原生宿主函数的高级委托形状。

命名空间：`AuroraScript.Runtime.Types`。类型：delegate。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClrDatumDelegate` 是最低级别的宿主函数形状。运行时传递活动上下文、所属模块、参数 span 以及 `ref` 结果槽，因此回调可以在不进行装箱或中间转换的情况下读写运行时值。

将委托包装在 [BondingFunction](API-Host-BondingFunction) 中以将其暴露为脚本可调用值，并使用 [Extended](API-Host-Extended) 的 span 读取器从 `args` 中提取类型化参数。

> [!TIP]
> 对于简单的宿主函数，将普通 CLR 委托传递给 `ScriptGlobal.Define` 通常更容易；仅当宿主需要原始 `ScriptDatum` 访问时才使用此形状。

## 快速参考

`ClrDatumDelegate` 的最小用法。

```csharp
ClrDatumDelegate answer = (
    ScriptContext ctx,
    ScriptObject module,
    Span<ScriptDatum> args,
    ref ScriptDatum result) =>
{
    result = ScriptDatum.FromNumber(42);
};
```

## 方法

### `Invoke`

```csharp
void Invoke(ScriptContext ctx, ScriptObject module, Span<ScriptDatum> args, ref ScriptDatum result)
```

由运行时调用的委托签名。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `ctx` | `ScriptContext` | 是 | 活动的脚本执行上下文。 |
| `module` | `ScriptObject` | 是 | 拥有调用的模块或对象。 |
| `args` | `Span<ScriptDatum>` | 是 | 脚本提供的位置参数。 |
| `result` | `ref ScriptDatum` | 是 | 接收返回值的槽。 |

**返回值**

无。返回值写入 `result`。

**行为**

`args` 是基于栈的 span，仅在调用期间有效；复制宿主需要保留的任何值。

```csharp
ClrDatumDelegate add = (
    ScriptContext ctx,
    ScriptObject module,
    Span<ScriptDatum> args,
    ref ScriptDatum result) =>
{
    if (args.TryGetNumber(0, out var left) && args.TryGetNumber(1, out var right))
        result = ScriptDatum.FromNumber(left + right);
};
```
