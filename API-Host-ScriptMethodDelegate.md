# ScriptMethodDelegate

host 持有的可调用脚本方法的委托形式。

命名空间：`AuroraScript.Runtime`。种类：delegate。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

host 持有的可调用脚本方法的委托形式。

## 快速参考

`ScriptMethodDelegate` 的最小用法。

```csharp
ScriptMethodDelegate echo = (userState, arguments) =>
    arguments.Length == 0 ? ScriptDatum.Null : arguments[0];

var echoed = echo(null, ScriptDatum.FromNumber(42));
Console.WriteLine(echoed.Number); // 42
```

## 方法

### `Invoke`

```csharp
ScriptDatum Invoke(ScriptObject userState = null, params ScriptDatum[] arguments)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `userState` | `ScriptObject` | 否 | 与执行上下文关联的用户状态。 |
| `arguments` | `ScriptDatum[]` | 否 | 传递给脚本或回调的参数数组。 |

**返回值**

返回 `ScriptDatum`。
