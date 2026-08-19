# FileScriptSourceResolver

默认文件系统 Resolver 的向后兼容别名。
> Backward-compatible alias for the default file-system resolver.

命名空间：`AuroraScript.Source`。类型：class。

> Namespace: `AuroraScript.Source`. Kind: class.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

FileScriptSourceResolver 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> Backward-compatible alias for the default file-system resolver.

**注意**

新宿主代码应优先使用 `ScriptSources.FileSystem(root)` 或 `FileSystemScriptSourceResolver`。
> Prefer ScriptSources.FileSystem(root) or FileSystemScriptSourceResolver for new host code.

## 简单示例

> Simple Example

下面是 `FileScriptSourceResolver` 的最小使用方式。
> A minimal use of `FileScriptSourceResolver`.

```csharp
// 兼容旧代码；新代码优先使用 ScriptSources.FileSystem。
var resolver = FileScriptSourceResolver.Instance;
```

## 成员

> Members

### `static readonly FileScriptSourceResolver Instance`

读取 `Instance` 字段。
> Use the member according to its public signature.

**Parameters:**

- 无。
  > None.

**Returns**

返回 `FileScriptSourceResolver`。
> Returns `FileScriptSourceResolver`.

**调用示意**

以下示例展示调用形状；将占位实例和参数替换为宿主中的实际值。
> The example shows the call shape; replace placeholder instances and arguments with actual host values.

```csharp
var current = FileScriptSourceResolver.Instance;
```
