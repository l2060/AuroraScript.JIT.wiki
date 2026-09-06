# ClrGetterDelegate

宿主支持的动态 getter 的高级委托形状。

命名空间：`AuroraScript.Runtime.Types`。类型：delegate。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClrGetterDelegate` 按需计算属性值。运行时传递被读取的对象以及 `ref` 结果槽，因此宿主可以返回实时状态，而非先前捕获的值。将委托包装在 [BondingGetter](API-Host-BondingGetter) 中以将其暴露为只读属性，或与 [`ClrSetterDelegate`](API-Host-ClrSetterDelegate) 一起包装在 [`BondingAccessor`](API-Host-BondingAccessor) 中。

## 快速参考

`ClrGetterDelegate` 的最小用法。

```csharp
ClrGetterDelegate getAnswer = (
    ScriptObject target,
    ref ScriptDatum result) =>
{
    result = ScriptDatum.FromNumber(42);
};
```

## 方法

### `Invoke`

```csharp
void Invoke(ScriptObject @object, ref ScriptDatum result)
```

每次属性读取时由运行时调用的委托签名。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `object` | `ScriptObject` | 是 | 读取属性的对象。 |
| `result` | `ref ScriptDatum` | 是 | 接收读取值的槽。 |

**返回值**

无。读取值写入 `result`。

**行为**

每次读取都会运行回调，因此保持其轻量且无副作用。

```csharp
ClrGetterDelegate now = (
    ScriptObject target,
    ref ScriptDatum result) =>
{
    result = ScriptDatum.FromDate(DateTime.UtcNow);
};
```
