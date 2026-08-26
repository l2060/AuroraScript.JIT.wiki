# ClosureFunction

由 `GetMethod` 和函数值属性返回的已编译脚本函数对象。

命名空间：`AuroraScript.Runtime.Types`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClosureFunction` 是已编译脚本函数及其捕获环境的句柄。宿主从 [ScriptDomain](API-Host-ScriptDomain).`GetMethod` 或通过读取函数值属性获得它，然后直接调用。

> [!TIP]
> 对于普通调用，优先使用 `ScriptDomain.Execute`。当宿主需要控制 `ScriptContext` 或反复调用同一闭包时（例如从宿主存储的回调中）使用 `ClosureFunction`。

## 快速参考

`ClosureFunction` 的最小用法。

```csharp
var run = domain.GetMethod("MAIN", "run");
if (run is not null)
{
    var result = run.InvokeClrDetached(ScriptDatum.FromNumber(20));
    Console.WriteLine(result);
}
```

## 字段

### `FuncName`

```csharp
string FuncName
```

脚本函数名称。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(run.FuncName);
```

### `Module`

```csharp
ScriptModule Module
```

函数编译所在的模块。

**参数**

无。

**返回值**

返回 `ScriptModule`。

```csharp
var module = run.Module;
```

## 方法

### `InvokeClr`

```csharp
ScriptDatum InvokeClr(ScriptContext ctx, params ScriptDatum[] args)
```

使用活动的脚本上下文调用闭包。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `ctx` | `ScriptContext` | 是 | 活动的脚本执行上下文。 |
| `args` | `ScriptDatum[]` | 否 | 传递给函数的位置参数。 |

**返回值**

返回 `ScriptDatum`。

**行为**

在已处于脚本执行内部时使用此重载，例如从收到 `ScriptContext` 的宿主回调中。

```csharp
ClrDatumDelegate invoke = (
    ScriptContext ctx,
    ScriptObject module,
    Span<ScriptDatum> args,
    ref ScriptDatum result) =>
{
    result = run.InvokeClr(ctx, ScriptDatum.FromNumber(20));
};
```

### `InvokeClrDetached`

```csharp
ScriptDatum InvokeClrDetached(params ScriptDatum[] args)
ScriptDatum InvokeClrDetached(ScriptObject userState, params ScriptDatum[] args)
```

从新的根上下文调用闭包；用于延迟或异步宿主调用。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `userState` | `ScriptObject` | 是 | 附加到新根上下文的宿主状态。第二个重载使用。 |
| `args` | `ScriptDatum[]` | 否 | 传递给函数的位置参数。 |

**返回值**

返回 `ScriptDatum`。

**行为**

调用会创建自己的根上下文，因此在原始 `Execute` 调用返回后仍然安全。

```csharp
var result = run.InvokeClrDetached(ScriptDatum.FromNumber(20));
```
