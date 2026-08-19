# NumberValue

不可变的脚本数值包装类型。
> Immutable script number wrapper.

命名空间：`AuroraScript.Runtime.Types`。类型：class。

> Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

NumberValue 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> Immutable script number wrapper.

## 简单示例

> Simple Example

下面是 `NumberValue` 的最小使用方式。
> A minimal use of `NumberValue`.

```csharp
var count = NumberValue.Of(42);

Console.WriteLine(count.Int32Value); // 42
```

## 成员

> Members

### `NumberValue(double dValue = 0)`

创建 `NumberValue` 实例。
> Use the member according to its public signature.

**Parameters:**

- `dValue`  
  按签名提供的 `double` 参数。
  > The `double` parameter required by the signature.

**Returns**

新建的 `NumberValue` 实例。
> A new `NumberValue` instance.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
var value = new NumberValue(/* 参数 */);
```

### `double DoubleValue`

读取 `DoubleValue` 属性。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `double`。
> Returns `double`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
NumberValue value = /* 从宿主 API 获取实例 */;
var current = value.DoubleValue;
```

### `int Int32Value`

读取 `Int32Value` 属性。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `int`。
> Returns `int`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
NumberValue value = /* 从宿主 API 获取实例 */;
var current = value.Int32Value;
```

### `long Int64Value`

读取 `Int64Value` 属性。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `long`。
> Returns `long`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
NumberValue value = /* 从宿主 API 获取实例 */;
var current = value.Int64Value;
```

### `static NumberValue Of(double value)`

调用 `Of` 完成其公开操作。
> Use the member according to its public signature.

**Parameters:**

- `value`  
  要处理、保存或转换的值。
  > Value to process, store, or convert.

**Returns**

返回 `NumberValue`。
> Returns `NumberValue`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
var result = NumberValue.Of(/* value */);
```
