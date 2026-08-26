# 异常与诊断

AuroraScript 宿主异常层次结构及其携带的诊断类型概述。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

AuroraScript 的异常层次结构以 [AuroraException](API-Host-AuroraException) 为根。编译失败使用 [AuroraCompilationException](API-Host-AuroraCompilationException) 及其诊断；运行时失败使用 [AuroraRuntimeException](API-Host-AuroraRuntimeException) 和脚本堆栈帧。

每个异常页面记录完整的成员列表；本页展示这些类型在宿主边界处如何组合。

## 快速参考

| 类型 | 抛出方 | 携带内容 |
|---|---|---|
| [AuroraException](API-Host-AuroraException) | 任何引擎操作 | 消息和可选的内部异常。 |
| [AuroraCompilationException](API-Host-AuroraCompilationException) | `BuildAsync`、`CompileBlock` | 一条或多条 [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic) 记录。 |
| [AuroraRuntimeException](API-Host-AuroraRuntimeException) | `Execute`、闭包调用 | 模块名称、行号以及 [AuroraStackTrace](API-Host-AuroraStackTrace) 帧。 |

```csharp
try
{
    await engine.BuildAsync("main.as");
    using var domain = engine.CreateDomain();
    domain.Execute("MAIN", "run");
}
catch (AuroraCompilationException ex)
{
    Console.Error.WriteLine($"{ex.FileName}:{ex.LineNumber}:{ex.ColumnNumber}");
    Console.Error.WriteLine(ex.FirstDiagnostic.Message);
}
catch (AuroraRuntimeException ex)
{
    Console.Error.WriteLine($"{ex.ModuleName}:{ex.LineNumber}");
    foreach (var frame in ex.StackTrace)
        Console.Error.WriteLine(frame);
}
```

## AuroraException

```csharp
AuroraException()
AuroraException(string message)
AuroraException(string message, Exception innerException)
```

基础引擎异常。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `message` | `string` | 否 | 错误描述。 |
| `innerException` | `Exception` | 否 | 可选的内部异常。 |

**返回值**

新的 `AuroraException` 实例。

```csharp
throw new AuroraException("Engine configuration is invalid.");
```

## AuroraCompilationException

```csharp
AuroraCompilationException(IEnumerable<AuroraCompilationDiagnostic> diagnostics)
```

聚合编译异常。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `diagnostics` | `IEnumerable<AuroraCompilationDiagnostic>` | 是 | 一条或多条诊断。 |

**返回值**

新的 `AuroraCompilationException` 实例。

**成员**

`Diagnostics`、`Count`、`FirstDiagnostic`、`FileName`、`LineNumber`、`ColumnNumber` 和 `ToString()` 读取全部或第一条编译诊断以及便于显示的文件和位置详情。

```csharp
catch (AuroraCompilationException ex)
{
    Console.WriteLine($"{ex.FileName}:{ex.LineNumber}:{ex.ColumnNumber}");
    Console.WriteLine(ex.Diagnostics[0].Message);
}
```

## AuroraCompilationDiagnostic

**成员**

`Message`、`Location`、`FileName`、`LineNumber`、`ColumnNumber` 和 `ToString()` 提供错误文本、其 `SourceSpan` 以及显示位置。

```csharp
AuroraCompilationDiagnostic diagnostic = ex.FirstDiagnostic;
Console.WriteLine(diagnostic.ToString());
```

## AuroraRuntimeException

```csharp
AuroraRuntimeException(Exception ex, IReadOnlyList<AuroraStackTrace> stackTrace)
AuroraRuntimeException(string message)
AuroraRuntimeException(ScriptError error)
```

带有脚本上下文的运行时异常。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `ex` | `Exception` | 是 | 底层异常。第一个重载必需。 |
| `stackTrace` | `IReadOnlyList<AuroraStackTrace>` | 是 | 脚本堆栈帧。第一个重载必需。 |
| `message` | `string` | 是 | 错误描述。第二个重载必需。 |
| `error` | `ScriptError` | 是 | 脚本错误值。第三个重载必需。 |

**返回值**

新的 `AuroraRuntimeException` 实例。

**成员**

`ModuleName`、`LineNumber`、`StackTrace` 和 `ToString()` 显示运行时错误来源、行号和脚本调用堆栈。

```csharp
catch (AuroraRuntimeException ex)
{
    Console.WriteLine($"{ex.ModuleName}:{ex.LineNumber}");
    foreach (var frame in ex.StackTrace) Console.WriteLine(frame);
}
```

## SourceSpan

**成员**

`None`、`StartLine`、`StartColumn`、`EndLine`、`EndColumn`、`Offset`、`Length`、`FileName` 和 `ToString()` 描述源代码范围。参见 [SourceSpan](API-Host-SourceSpan)。

```csharp
var location = diagnostic.Location;
Console.WriteLine($"{location.FileName}:{location.StartLine}:{location.StartColumn}");
```

## AuroraStackTrace

```csharp
AuroraStackTrace(string path, string method, int line)
```

单个脚本堆栈帧。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `path` | `string` | 是 | 脚本路径。 |
| `method` | `string` | 是 | 方法名称。 |
| `line` | `int` | 是 | 行号。 |

**成员**

`FileName`、`FullPath`、`Method`、`Line` 和 `ToString()`。参见 [AuroraStackTrace](API-Host-AuroraStackTrace)。

```csharp
var frame = new AuroraStackTrace("scripts/main.as", "run", 12);
Console.WriteLine(frame.ToString());
```
