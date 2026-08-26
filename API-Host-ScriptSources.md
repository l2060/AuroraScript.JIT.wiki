# ScriptSources

内置脚本源工厂

[返回 .NET Host API 参考](API-Host-Reference)

> [!NOTE]
> 内置解析器在内部将根目录和完整路径规范化为使用 '/' 分隔符。
> 入口路径从解析器根目录解析。import/include 依赖项从导入源的完整路径解析。
> 复合读取通过 `ScriptSourceReference.BaseDirectory` 路由，`BuildAsync()` 枚举按规范化的 `FullPath` 去重。
## 概述

`ScriptSources` 提供最常见解析器的工厂：文件系统、内存和有序组合。解析器仅解析路径、读取源文本和枚举源；编译器构建模块图。

## 方法

### `FileSystem`

创建以目录为根的解析器。

```csharp
FileSystemScriptSourceResolver FileSystem(string root, Encoding encoding = null)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `root` | `string` | 是 | 脚本根目录。 |
| `encoding` | `Encoding` | 否 | 可选文本编码。 |

**返回值**

`FileSystemScriptSourceResolver`。

```csharp
var resolver = ScriptSources.FileSystem("./scripts");
```

### `Memory`

创建以所提供源命名空间为根的内存虚拟源解析器。

```csharp
MemorySourceResolver Memory(string root = "mem://")
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `root` | `string` | 否 | 可选虚拟根目录；默认为 `mem://`。 |

**返回值**

`MemorySourceResolver`。

```csharp
var resolver = ScriptSources.Memory("mem://app/")
    .Add("main.as", "@module(MAIN); export func run() { return 42; }");
```

### `Composite`

创建有序解析器组合。第一个解析到目标的解析器获胜。

```csharp
CompositeScriptSourceResolver Composite(params IScriptSourceResolver[] resolvers)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `resolvers` | `IScriptSourceResolver[]` | 否 | 按优先级排序的解析器；靠前的条目优先。 |

**返回值**

`CompositeScriptSourceResolver`。

```csharp
var resolver = ScriptSources.Composite(
    ScriptSources.Memory("./scripts").Add("generated.as", "@module(GEN);"),
    ScriptSources.FileSystem("./scripts"));
```

内存覆盖层仅当解析到的目标位于较早的内存根目录下时，才能覆盖文件源。
