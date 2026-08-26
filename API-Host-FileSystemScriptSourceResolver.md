# FileSystemScriptSourceResolver

以目录为根目录的默认文件系统源解析器。

命名空间：`AuroraScript.Source`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`FileSystemScriptSourceResolver` 从磁盘读取脚本。入口路径从 `Root` 解析；`import` 和 `include` 依赖从导入文件的目录解析。直接创建或通过 `ScriptSources.FileSystem(root)` 创建。

> [!NOTE]
> - 依赖解析遵循 `importer.FullPath`，如果相对路径指向该处且文件存在，可能会解析到 `Root` 之外。
> - 此解析器返回的引用仍使用此解析器的 `Root` 作为 `BaseDirectory`，因此 `GetSourceAsync` 会路由回此处。

## 快速参考

`FileSystemScriptSourceResolver` 的最小用法。

```csharp
var resolver = ScriptSources.FileSystem("./scripts");

var options = EngineOptions.Default.WithCompiler(builder =>
    builder.SourceResolver = resolver);
```

## 构造函数

### `FileSystemScriptSourceResolver`

```csharp
FileSystemScriptSourceResolver(string root = null, Encoding encoding = null)
```

创建以目录为根的解析器。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `root` | `string` | 否 | 脚本根目录。 |
| `encoding` | `Encoding` | 否 | 读取源文件使用的文本编码。 |

**返回值**

新的 `FileSystemScriptSourceResolver` 实例。

```csharp
var resolver = new FileSystemScriptSourceResolver("./scripts");
```

## 属性

### `Root`

```csharp
string Root
```

此解析器的规范化根目录。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(resolver.Root);
```

## 方法

### `ResolveAsync`

```csharp
ValueTask<ScriptSourceReference?> ResolveAsync(ScriptSourceReference? importer, string requestedPath, ScriptResolveContext context, CancellationToken cancellationToken = default)
```

从 `Root` 解析入口，或从导入文件路径解析依赖。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `importer` | `ScriptSourceReference?` | 是 | 导入源，或入口路径时为 `null`。 |
| `requestedPath` | `string` | 是 | 脚本中写入的原始路径。 |
| `context` | `ScriptResolveContext` | 是 | 携带扩展名和编码的解析上下文。 |
| `cancellationToken` | `CancellationToken` | 否 | 可取消操作的令牌。 |

**返回值**

文件存在时返回 [ScriptSourceReference](API-Host-ScriptSourceReference)；否则返回 `null`。

```csharp
var reference = await resolver.ResolveAsync(
    null,
    "main.as",
    new ScriptResolveContext(".as"));
```

### `GetSourceAsync`

```csharp
ValueTask<ScriptSource> GetSourceAsync(ScriptSourceReference reference, CancellationToken cancellationToken = default)
```

返回已解析引用的源文本。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `reference` | `ScriptSourceReference` | 是 | 先前为此解析器根产生的引用。 |
| `cancellationToken` | `CancellationToken` | 否 | 可取消操作的令牌。 |

**返回值**

返回 [ScriptSource](API-Host-ScriptSource)。

```csharp
if (reference is not null)
{
    var source = await resolver.GetSourceAsync(reference.Value);
    Console.WriteLine(source.SourcePath);
}
```

### `GetAllSourcesAsync`

```csharp
IAsyncEnumerable<ScriptSource> GetAllSourcesAsync(ScriptSourceQuery query, CancellationToken cancellationToken = default)
```

枚举 `Root` 下的脚本文件，供 `BuildAsync()` 使用。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `query` | `ScriptSourceQuery` | 是 | 携带脚本扩展名和编码的查询。 |
| `cancellationToken` | `CancellationToken` | 否 | 可取消枚举的令牌。 |

**返回值**

返回 `IAsyncEnumerable<ScriptSource>`。

**行为**

文件系统解析器不应用语言服务器工作区目录过滤器，例如 `bin`、`obj` 或 `node_modules`。

```csharp
await foreach (var source in resolver.GetAllSourcesAsync(new ScriptSourceQuery(".as")))
{
    Console.WriteLine(source.FullPath);
}
```
