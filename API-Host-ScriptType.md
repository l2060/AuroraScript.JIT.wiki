# ScriptType

脚本可见类型构造对象的高级抽象基类。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

脚本可见类型构造对象的高级抽象基类。

大多数 host 代码应通过 `RuntimeOptionsBuilder.RegisterCLRType` 暴露 CLR 类型，而不是继承 `ScriptType`。

## 快速参考

`ScriptType` 的最小用法。

```csharp
var options = EngineOptions.Default.WithRuntime(runtime =>
{
    runtime.RegisterCLRType<DateTime>("HostDate", TypeAccess.Constructor);
});
var engine = new AuroraEngine(options);
```

## 属性

### `Name`

```csharp
string Name
```

**参数**

无。

**返回值**

返回 `string`。

## 方法

### `Construct`

```csharp
void Construct(ScriptContext ctx, Span<ScriptDatum> args, ref ScriptDatum result)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `ctx` | `ScriptContext` | 是 | 当前脚本执行上下文。 |
| `args` | `Span<ScriptDatum>` | 是 | 传递给脚本或回调的参数数组。 |
| `result` | `ScriptDatum` | 是 | 接收调用结果的变量。 |

**返回值**

无。
