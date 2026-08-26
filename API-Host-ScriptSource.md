# ScriptSource and References

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`ScriptSource` 表示源文本和路径标识；`MemorySource` 是基于字符串的实现；`ScriptSourceReference` 是解析后产生的稳定标识。解析器通常创建这些类型，而应用程序代码通常使用 `ScriptSources`。

## 属性

### `BaseDirectory`

用于模块相对路径和源读取路由的解析器根目录。

```csharp
string BaseDirectory
```

**返回值**

解析器根目录、模块相对路径、完整或虚拟路径，以及源文本。

```csharp
ScriptSource source = new MemorySource("mem://app/", "mem://app/main.as", "@module(MAIN);");
Console.WriteLine(source.FullPath);
Console.WriteLine(source.Code);
```

### `SourcePath`

编译器和运行时使用的模块相对路径。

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
