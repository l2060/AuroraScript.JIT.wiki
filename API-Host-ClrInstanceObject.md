# ClrInstanceObject

包装 CLR 对象实例的 `ScriptObject`。
> ScriptObject wrapper around a CLR object instance.

命名空间：`AuroraScript.Runtime.Interop`。类型：class。

> Namespace: `AuroraScript.Runtime.Interop`. Kind: class.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

ClrInstanceObject 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> ScriptObject wrapper around a CLR object instance.

**注意**

宿主通常在 `ClrMarshaller` 包装已注册 CLR 对象后获得该类型。
> Hosts commonly receive this when ClrMarshaller wraps a registered CLR object.

## 简单示例

> Simple Example

下面是 `ClrInstanceObject` 的最小使用方式。
> A minimal use of `ClrInstanceObject`.

```csharp
var result = domain.Execute("MAIN", "create");
if (result.Object is ClrInstanceObject wrapper)
{
    Console.WriteLine(wrapper.Instance);
}
```

## 成员

> Members

### `object Instance`

读取 `Instance` 字段。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `object`。
> Returns `object`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
ClrInstanceObject value = /* 从宿主 API 获取实例 */;
var current = value.Instance;
```
