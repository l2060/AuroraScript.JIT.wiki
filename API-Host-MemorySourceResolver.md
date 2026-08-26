# MemorySourceResolver

内存 `IScriptSourceResolver` 实现。

命名空间：`AuroraScript.Source`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`MemorySourceResolver` 从虚拟路径表而非磁盘提供脚本，适用于生成的代码、未保存的编辑器缓冲区和测试。直接创建或通过 `ScriptSources.Memory(root)` 创建。

> [!NOTE]
> - `ResolveAsync` 仅返回落在 `Root` 下且存在于内存表中的源。
> - 在 [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver) 中将内存放在文件系统之前，以覆盖解析目标落在内存根下的磁盘源。
> - 当解析目标在内存根下时，父内存根可以覆盖子文件系统依赖。

## 快速参考

`MemorySourceResolver` 的最小用法。

```csharp
var resolver = new MemorySourceResolver("mem://app/")
    .Add("main.as", "@module(MAIN); export func run() { return 42; }");

Console.WriteLine(resolver.Root); // mem://app/
```

## 构造函数

### `MemorySourceResolver`

```csharp
MemorySourceResolver(string root = "mem://app/")
```

创建以虚拟源命名空间为根的解析器。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `root` | `string` | 否 | 虚拟根；默认为 `mem://app/`。 |

**返回值**

新的 `MemorySourceResolver` 实例。

```csharp
var resolver = new MemorySourceResolver("mem://app/");
```

## 属性

### `Root`

```csharp
string Root
```

此解析器的规范化虚拟根。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(resolver.Root); // mem://app/
```

## 方法

### `Add`

```csharp
MemorySourceResolver Add(string path, string source)
```

添加或替换虚拟内存源。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `path` | `string` | 是 | 绝对路径或相对于 `Root` 的路径。 |
| `source` | `string` | 是 | 为该路径存储的脚本文本。 |

**返回值**

返回同一 `MemorySourceResolver`，因此可以链式调用。

**行为**

`path` 可以是绝对路径或相对于 `Root` 的路径。存储前会规范化为使用 `/` 分隔符的完整源路径。

```csharp
var resolver = new MemorySourceResolver("mem://app/")
    .Add("main.as", "@module(MAIN); export func run() { return 42; }")
    .Add("lib/util.as", "export func id(value) { return value; }");
```

The host-addressable entry is explicitly named. The helper can remain anonymous because imports resolve it by path.
