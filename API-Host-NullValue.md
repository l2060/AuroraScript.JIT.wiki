# NullValue

表示脚本 `null` 的单例对象。
> Singleton script null object.

命名空间：`AuroraScript.Runtime.Types`。类型：class。

> Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

NullValue 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> Singleton script null object.

## 简单示例

> Simple Example

下面是 `NullValue` 的最小使用方式。
> A minimal use of `NullValue`.

```csharp
var missing = NullValue.Instance;

Console.WriteLine(ReferenceEquals(missing, NullValue.Instance)); // True
```

## 成员

> Members

### `static readonly NullValue Instance`

读取 `Instance` 字段。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `NullValue`。
> Returns `NullValue`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
var current = NullValue.Instance;
```
