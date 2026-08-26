# AuroraRuntimeException

带有脚本级堆栈跟踪信息的运行时异常。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

执行已编译脚本代码失败时会引发 `AuroraRuntimeException`。除常规 CLR 异常数据外，它还暴露失败模块、脚本行号以及脚本级调用堆栈（以 [AuroraStackTrace](API-Host-AuroraStackTrace) 帧表示），使宿主能够以脚本术语而非 CLR 术语报告错误。

> [!TIP]
> 捕获 [AuroraCompilationException](API-Host-AuroraCompilationException) 以获取编译诊断；捕获 `AuroraRuntimeException` 以获取脚本堆栈跟踪。

## 快速参考

`AuroraRuntimeException` 的最小用法。

```csharp
try
{
    domain.Execute("MAIN", "run");
}
catch (AuroraRuntimeException ex)
{
    Console.Error.WriteLine($"{ex.ModuleName}:{ex.LineNumber}");
}
```

## 构造函数

### `AuroraRuntimeException`

```csharp
AuroraRuntimeException(Exception ex, IReadOnlyList<AuroraStackTrace> stackTrace)
AuroraRuntimeException(string message)
AuroraRuntimeException(ScriptError error)
```

从带有脚本帧的底层异常、纯消息或脚本 `ScriptError` 值创建运行时异常。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `ex` | `Exception` | 是 | 要包装的底层异常。第一个重载必需。 |
| `stackTrace` | `IReadOnlyList<AuroraStackTrace>` | 是 | 失败时捕获的脚本堆栈帧。第一个重载必需。 |
| `message` | `string` | 是 | 错误描述。第二个重载必需。 |
| `error` | `ScriptError` | 是 | 脚本错误值。第三个重载必需。 |

**返回值**

新的 `AuroraRuntimeException` 实例。

```csharp
throw new AuroraRuntimeException("Script execution was rejected by the host.");
```

## 字段

### `ModuleName`

```csharp
string ModuleName
```

失败所归属的模块。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(ex.ModuleName);
```

### `LineNumber`

```csharp
int LineNumber
```

失败所归属的脚本行号。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.Error.WriteLine($"{ex.ModuleName}:{ex.LineNumber}");
```

### `StackTrace`

```csharp
IReadOnlyList<AuroraStackTrace> StackTrace
```

失败发生时捕获的脚本级调用堆栈。

**参数**

无。

**返回值**

返回 `IReadOnlyList<AuroraStackTrace>`。

**行为**

帧是脚本帧，而非 CLR 帧；对每个帧调用 `ToString()` 以获取显示行。

```csharp
foreach (var frame in ex.StackTrace)
    Console.Error.WriteLine(frame);
```

## 方法

### `ToString`

```csharp
string ToString()
```

将异常及其脚本堆栈跟踪格式化为可显示的文本。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.Error.WriteLine(ex.ToString());
```
