# AuroraStackTrace

单个脚本堆栈帧。

命名空间：`AuroraScript.Runtime`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`AuroraStackTrace` 描述脚本级调用堆栈的一帧：脚本文件、方法和行号。宿主通常从 [AuroraRuntimeException](API-Host-AuroraRuntimeException).`StackTrace` 读取帧，而非自行构造；但构造函数是公共的，宿主可以合成帧用于自己的错误报告。

## 快速参考

`AuroraStackTrace` 的最小用法。

```csharp
var frame = new AuroraStackTrace(
    "scripts/main.as",
    "main",
    12);

Console.WriteLine(frame);
```

## 构造函数

### `AuroraStackTrace`

```csharp
AuroraStackTrace(string path, string method, int line)
```

创建脚本堆栈帧。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `path` | `string` | 是 | 帧所属的脚本路径。 |
| `method` | `string` | 是 | 脚本方法名称。 |
| `line` | `int` | 是 | 脚本行号。 |

**返回值**

新的 `AuroraStackTrace` 实例。

```csharp
var frame = new AuroraStackTrace("scripts/main.as", "run", 12);
```

## 字段

### `FileName`

```csharp
string FileName
```

帧路径的文件名部分。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(frame.FileName);
```

### `FullPath`

```csharp
string FullPath
```

帧的完整脚本路径。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(frame.FullPath);
```

### `Method`

```csharp
string Method
```

帧的脚本方法名称。

**参数**

无。

**返回值**

返回 `string`。

```csharp
Console.WriteLine(frame.Method);
```

### `Line`

```csharp
int Line
```

帧的脚本行号。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.WriteLine($"{frame.FileName}:{frame.Line}");
```

## 方法

### `ToString`

```csharp
string ToString()
```

将帧格式化为可显示的堆栈行。

**参数**

无。

**返回值**

返回 `string`。

```csharp
foreach (var frame in ex.StackTrace)
    Console.Error.WriteLine(frame.ToString());
```
