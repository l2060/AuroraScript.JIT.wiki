# MemorySource

由内存字符串支持的脚本源。

命名空间：`AuroraScript.Source`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`MemorySource` 是宿主已持有文本的 [ScriptSource](API-Host-ScriptSource) 实现：生成的代码、未保存的编辑器缓冲区或从数据库加载的记录。自定义解析器通常从 `GetSourceAsync` 和 `GetAllSourcesAsync` 返回此类型的实例。

## 快速参考

`MemorySource` 的最小用法。

```csharp
var source = new MemorySource(
    "mem://app/",
    "main.as",
    "@module(MAIN); export func run() { return 42; }");

Console.WriteLine(source.SourcePath); // main.as
```

## 构造函数

### `MemorySource`

```csharp
MemorySource(string baseDirectory, string fullPath, string text)
```

在内存字符串上创建源。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `baseDirectory` | `string` | 是 | 拥有该源的解析器根。 |
| `fullPath` | `string` | 是 | 规范化的完整路径或虚拟源标识符。 |
| `text` | `string` | 是 | 脚本文本。 |

**返回值**

新的 `MemorySource` 实例。

```csharp
var source = new MemorySource("mem://app/", "main.as", "@module(MAIN);");
```

## 属性

### `BaseDirectory`

```csharp
string BaseDirectory
```

用于模块相对路径和源读取路由的解析器根。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(source.BaseDirectory); // mem://app/
```

### `SourcePath`

```csharp
string SourcePath
```

编译器和运行时使用的模块相对路径。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(source.SourcePath); // main.as
```

### `FullPath`

```csharp
string FullPath
```

绝对文件路径或虚拟源标识符。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(source.FullPath);
```

### `Code`

```csharp
string Code
```

此源持有的脚本文本。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(source.Code);
```

## 方法

### `ReadSource`

```csharp
string ReadSource()
```

返回脚本文本。

**参数**

无。

**返回值**

返回 `string`。

**行为**

文本已在内存中，因此读取不会触及文件系统。

```csharp
var code = source.ReadSource();
```
