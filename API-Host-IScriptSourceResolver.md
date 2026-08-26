# IScriptSourceResolver

从文件、内存、数据库、虚拟目录、嵌入资源或远程存储加载脚本的宿主扩展点。

命名空间：`AuroraScript.Source`。类型：interface。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

实现 `IScriptSourceResolver` 以从数据库、对象存储、嵌入资源或虚拟目录加载脚本。使用稳定的规范化引用，并在解析相对 import 和 include 时保留 `importer` 上下文。

构建流水线为：解析器原始路径，然后 `ModuleGraph` 调用 `ResolveAsync`，再调用 `GetSourceAsync`。

> [!NOTE]
> - 解析器仅定义编译器的源宇宙。它不决定源是否在编辑器中打开。
> - 解析器不应硬编码语言服务器工作区目录过滤；编辑器和索引策略属于核心解析器之外。
> - 在内部对虚拟路径和规范化的文件系统路径使用 `/`。

> [!IMPORTANT]
> 以下示例仅展示接口形状。生产解析器必须规范化路径、遵守取消，并按 `reference.BaseDirectory` 路由 `GetSourceAsync`。

## 快速参考

内置实现涵盖常见情况；仅在为自定义存储时才实现接口。

| 需求 | 使用 |
|---|---|
| 磁盘上的文件 | [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver) |
| 生成的或未保存的源 | [MemorySourceResolver](API-Host-MemorySourceResolver) |
| 分层查找 | [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver) |

## 属性

### `Root`

```csharp
string Root
```

此解析器表示的规范化源根。

**参数**

无。

**返回值**

返回 `string`。

**行为**

根是解析器标识的一部分。`ScriptSourceReference.BaseDirectory` 必须标识可以稍后读取源的解析器根。

```csharp
public string Root => "mem://tenant-a/";
```

## 方法

### `ResolveAsync`

```csharp
ValueTask<ScriptSourceReference?> ResolveAsync(ScriptSourceReference? importer, string requestedPath, ScriptResolveContext context, CancellationToken cancellationToken = default)
```

将入口、import 或 include 路径解析为稳定的源引用。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `importer` | `ScriptSourceReference?` | 是 | 导入源，或入口路径时为 `null`。 |
| `requestedPath` | `string` | 是 | 脚本中写入的原始路径。解析器不会规范化它。 |
| `context` | `ScriptResolveContext` | 是 | 携带扩展名和编码的解析上下文。 |
| `cancellationToken` | `CancellationToken` | 否 | 可取消操作的令牌。 |

**返回值**

稳定的 [ScriptSourceReference](API-Host-ScriptSourceReference)，或 `null`。

**行为**

- 当 `importer` 为 `null` 时，从 `Root` 将 `requestedPath` 解析为入口路径。
- 当 `importer` 存在时，从 `importer.FullPath` 的目录解析 `requestedPath`。
- 当源不存在或解析目标不属于此解析器命名空间时返回 `null`。
- 在构建解析器时规范化根和索引源键，而非在每次比较时。

```csharp
public ValueTask<ScriptSourceReference?> ResolveAsync(
    ScriptSourceReference? importer,
    string requestedPath,
    ScriptResolveContext context,
    CancellationToken cancellationToken = default)
{
    var fullPath = Root + requestedPath;
    return ValueTask.FromResult<ScriptSourceReference?>(new ScriptSourceReference(Root, fullPath));
}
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

匹配的 [ScriptSource](API-Host-ScriptSource)。

**行为**

仅读取为此解析器根产生的引用。组合解析器在调用 `GetSourceAsync` 之前按精确规范化的 `BaseDirectory` 路由。

```csharp
public ValueTask<ScriptSource> GetSourceAsync(
    ScriptSourceReference reference,
    CancellationToken cancellationToken = default) =>
    ValueTask.FromResult<ScriptSource>(new MemorySource(Root, reference.FullPath, "@module(MAIN);"));
```

### `GetAllSourcesAsync`

```csharp
IAsyncEnumerable<ScriptSource> GetAllSourcesAsync(ScriptSourceQuery query, CancellationToken cancellationToken = default)
```

枚举 `BuildAsync()` 可见的源。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `query` | `ScriptSourceQuery` | 是 | 携带扩展名和编码的枚举过滤器。 |
| `cancellationToken` | `CancellationToken` | 否 | 可取消枚举的令牌。 |

**返回值**

`BuildAsync()` 可见的 [ScriptSource](API-Host-ScriptSource) 值的异步序列。

**行为**

- 返回的源应使用规范化的 `FullPath` 值，以便 [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver) 可以按源标识去重覆盖层。
- 编译器还使用解析器可见的项目源在模块分析之前发现可选的 `@global()` 声明文件。

```csharp
public async IAsyncEnumerable<ScriptSource> GetAllSourcesAsync(
    ScriptSourceQuery query,
    [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken = default)
{
    yield return new MemorySource(Root, Root + "main.as", "@module(MAIN);");
    await Task.CompletedTask;
}
```
