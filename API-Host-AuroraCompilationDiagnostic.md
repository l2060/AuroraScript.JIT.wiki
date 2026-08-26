# AuroraCompilationDiagnostic

面向宿主暴露的单个脚本编译诊断信息。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`AuroraCompilationDiagnostic` 承载编译器报告的一个编译问题：一条消息及其对应的源代码位置。宿主通常通过 [AuroraCompilationException](API-Host-AuroraCompilationException) 访问诊断信息，该异常暴露完整列表以及第一条记录。

`Location` 是权威的范围；`FileName`、`LineNumber` 和 `ColumnNumber` 是其便于显示的投影。

## 快速参考

`AuroraCompilationDiagnostic` 的最小用法。

```csharp
try
{
    await engine.BuildAsync("main.as");
}
catch (AuroraCompilationException ex)
{
    var diagnostic = ex.FirstDiagnostic;
    Console.Error.WriteLine($"{diagnostic.FileName}:{diagnostic.LineNumber}");
}
```

## 属性

### `Message`

```csharp
string Message
```

描述编译问题的诊断文本。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(diagnostic.Message);
```

### `Location`

```csharp
SourceSpan Location
```

诊断所指向的源代码范围。

**参数**

无。

**返回值**

返回 `SourceSpan`。

**行为**

`Location` 是一个 [SourceSpan](API-Host-SourceSpan)，当编译器没有可用范围时可以为 `SourceSpan.None`。

```csharp
var span = diagnostic.Location;
Console.Error.WriteLine($"{span.StartLine}:{span.StartColumn}");
```

### `FileName`

```csharp
string FileName
```

诊断所报告的源文件名。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(diagnostic.FileName);
```

### `LineNumber`

```csharp
int LineNumber
```

诊断所指向的行号。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.Error.WriteLine(diagnostic.LineNumber);
```

### `ColumnNumber`

```csharp
int ColumnNumber
```

诊断所指向的列号。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.Error.WriteLine(diagnostic.ColumnNumber);
```

## 方法

### `ToString`

```csharp
string ToString()
```

将诊断格式化为可显示的文本。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(diagnostic.ToString());
```
