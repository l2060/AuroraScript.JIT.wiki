# AuroraCompilationException

包含一个或多个脚本编译诊断信息的异常。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

当编译失败时会抛出 `AuroraCompilationException`。它聚合编译器产生的所有 [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic)，并在异常上直接暴露第一条诊断的文件、行号和列号，以便宿主无需遍历列表即可记录单个位置。

> [!TIP]
> 捕获 `AuroraCompilationException` 以获取编译诊断；捕获 [AuroraRuntimeException](API-Host-AuroraRuntimeException) 以获取脚本堆栈跟踪。

## 快速参考

`AuroraCompilationException` 的最小用法。

```csharp
try
{
    await engine.BuildAsync("main.as");
}
catch (AuroraCompilationException ex)
{
    foreach (var diagnostic in ex.Diagnostics)
        Console.Error.WriteLine(diagnostic);
}
```

## 构造函数

### `AuroraCompilationException`

```csharp
AuroraCompilationException(IEnumerable<AuroraCompilationDiagnostic> diagnostics)
```

从诊断序列创建编译异常。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `diagnostics` | `IEnumerable<AuroraCompilationDiagnostic>` | 是 | 要聚合到异常上的诊断信息。 |

**返回值**

新的 `AuroraCompilationException` 实例。

```csharp
throw new AuroraCompilationException(diagnostics);
```

## 属性

### `Diagnostics`

```csharp
IReadOnlyList<AuroraCompilationDiagnostic> Diagnostics
```

此异常携带的所有诊断信息。

**参数**

无。

**返回值**

返回 `IReadOnlyList<AuroraCompilationDiagnostic>`。

```csharp
foreach (var diagnostic in ex.Diagnostics)
    Console.Error.WriteLine(diagnostic.Message);
```

### `Count`

```csharp
int Count
```

此异常携带的诊断数量。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.Error.WriteLine($"{ex.Count} compilation error(s)");
```

### `FirstDiagnostic`

```csharp
AuroraCompilationDiagnostic FirstDiagnostic
```

列表中的第一条诊断，适用于单行摘要。

**参数**

无。

**返回值**

返回 `AuroraCompilationDiagnostic`。

```csharp
Console.Error.WriteLine(ex.FirstDiagnostic);
```

### `FileName`

```csharp
string FileName
```

异常所报告的源文件名。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(ex.FileName);
```

### `LineNumber`

```csharp
int LineNumber
```

异常所报告的行号。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.Error.WriteLine(ex.LineNumber);
```

### `ColumnNumber`

```csharp
int ColumnNumber
```

异常所报告的列号。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.Error.WriteLine($"{ex.FileName}:{ex.LineNumber}:{ex.ColumnNumber}");
```

## 方法

### `ToString`

```csharp
string ToString()
```

将异常及其诊断格式化为可显示的文本。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(ex.ToString());
```
