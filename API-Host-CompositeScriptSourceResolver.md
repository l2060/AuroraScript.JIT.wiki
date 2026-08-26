# CompositeScriptSourceResolver

有序解析器组合。靠前的解析器优先级更高。

命名空间：`AuroraScript.Source`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompositeScriptSourceResolver` 将多个 [IScriptSourceResolver](API-Host-IScriptSourceResolver) 实例链接为一个。顺序是优先级规则：放在文件系统解析器之前的内存覆盖层可以遮蔽解析目标落在内存根下的磁盘文件。使用 `ScriptSources.Composite(...)` 创建，或反复调用 `Add`。

> [!NOTE]
> - `ResolveAsync` 按顺序尝试解析器，使用原始导入器和请求路径。第一个非 null 引用获胜。
> - `GetSourceAsync` 按精确规范化的 `ScriptSourceReference.BaseDirectory` 路由，而非扫描目标路径。
> - `GetAllSourcesAsync` 按规范化的 `ScriptSource.FullPath` 去重，因此靠前的源会隐藏具有相同标识的靠后源。
> - 不需要 `ProviderId`；解析器顺序和 `BaseDirectory` 标识所选提供程序。

## 快速参考

`CompositeScriptSourceResolver` 的最小用法。

```csharp
var resolver = ScriptSources.Composite(
    ScriptSources.Memory("mem://app/")
        .Add("main.as", "@module(MAIN); export func run() { return 42; }"),
    ScriptSources.FileSystem("./scripts"));
```

## 属性

### `Root`

```csharp
string Root
```

组合报告的规范化根。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(resolver.Root);
```

## 方法

### `Add`

```csharp
CompositeScriptSourceResolver Add(IScriptSourceResolver resolver)
```

添加解析器并缓存其规范化根以供后续路由。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `resolver` | `IScriptSourceResolver` | 是 | 要追加的解析器。靠后的条目优先级更低。 |

**返回值**

返回同一 `CompositeScriptSourceResolver`，因此可以链式调用。

**行为**

根在添加解析器时规范化，而非在每次比较时，因此在宿主设置期间添加解析器，而非在编译期间。

```csharp
var resolver = new CompositeScriptSourceResolver()
    .Add(ScriptSources.Memory("mem://app/"))
    .Add(ScriptSources.FileSystem("./scripts"));
```
