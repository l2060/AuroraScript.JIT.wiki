# ScriptSourceQuery

`GetAllSourcesAsync` 使用的源码枚举查询选项。
> Query options used by GetAllSourcesAsync.

命名空间：`AuroraScript.Source`。类型：class。

> Namespace: `AuroraScript.Source`. Kind: class.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

ScriptSourceQuery 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> Query options used by GetAllSourcesAsync.

## 简单示例

> Simple Example

下面是 `ScriptSourceQuery` 的最小使用方式。
> A minimal use of `ScriptSourceQuery`.

```csharp
var query = new ScriptSourceQuery(".as", Encoding.UTF8);

Console.WriteLine(query.Extension); // .as
```

## 成员

> Members

### `ScriptSourceQuery(string extension, Encoding encoding = null)`

创建 `ScriptSourceQuery` 实例。
> Use the member according to its public signature.

**Parameters:**

- `extension`  
  脚本文件扩展名。
  > Script file extension.
- `encoding`  
  读写文本使用的编码。
  > Encoding used to read or write text.

**Returns**

新建的 `ScriptSourceQuery` 实例。
> A new `ScriptSourceQuery` instance.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
var value = new ScriptSourceQuery(/* 参数 */);
```

### `string Extension`

读取 `Extension` 属性。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `string`。
> Returns `string`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
ScriptSourceQuery value = /* 从宿主 API 获取实例 */;
var current = value.Extension;
```

### `Encoding Encoding`

读取 `Encoding` 属性。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `Encoding`。
> Returns `Encoding`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
ScriptSourceQuery value = /* 从宿主 API 获取实例 */;
var current = value.Encoding;
```
