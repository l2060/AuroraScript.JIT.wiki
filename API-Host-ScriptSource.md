# ScriptSource 与引用

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ScriptSource` 表示源文本和路径标识；`MemorySource` 是基于字符串的实现；`ScriptSourceReference` 是 Source Resolver 查找后产生的已解析引用。解析器通常创建这些类型，而应用代码通常使用 `ScriptSources`。

`FullPath` 是编译和运行时模块标识。`SourcePath` 是解析器相对源信息；`SourcePath` 和文件名都不会创建 `@module` 名称。

## 属性

### `BaseDirectory`

用于模块相对路径和源读取路由的解析器根。

```csharp
string BaseDirectory
```

**返回值**

解析器根、模块相对路径、完整或虚拟路径，以及源文本。

```csharp
ScriptSource source = new MemorySource("mem://app/", "mem://app/main.as", "@module(MAIN);");
Console.WriteLine(source.FullPath);
Console.WriteLine(source.Code);
```

### `SourcePath`

相对于解析器根的源路径。不是模块名称或模块标识。

```csharp
string SourcePath
```

**参数**

无。

**返回值**

返回 `string`。

### `FullPath`

绝对文件路径或虚拟源标识符。

```csharp
string FullPath
```

**参数**

无。

**返回值**

返回 `string`。

### `Code`

```csharp
string Code
```

**参数**

无。

**返回值**

返回 `string`。

## 方法

### `ReadSource`

```csharp
string ReadSource()
```

**参数**

无。

**返回值**

源文本。

```csharp
var source = new MemorySource("mem://app/", "mem://app/main.as", "@module(MAIN);");
var text = source.ReadSource();
```
