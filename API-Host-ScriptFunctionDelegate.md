# ScriptFunctionDelegate

高级 host 回调使用的底层已编译函数委托形式。

命名空间：`AuroraScript.Runtime`。种类：delegate。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

高级 host 回调使用的底层已编译函数委托形式。

## 快速参考

`ScriptFunctionDelegate` 的最小用法。

```csharp
ScriptFunctionDelegate countArguments = (ctx, args) =>
    ScriptDatum.FromNumber(args.Length);

```

## 方法

### `Invoke`

```csharp
ScriptDatum Invoke(ScriptContext ctx, Span<ScriptDatum> args)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `ctx` | `ScriptContext` | 是 | 当前脚本执行上下文。 |
| `args` | `Span<ScriptDatum>` | 是 | 传递给脚本或回调的参数数组。 |

**返回值**

返回 `ScriptDatum`。
