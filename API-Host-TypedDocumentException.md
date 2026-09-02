# TypedDocumentException

TDoc 诊断异常

命名空间：`AuroraScript.Runtime.Serialization`。种类：sealed class，继承 `AuroraException`。适用于 **4.0.0**。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`TypedDocumentException` 表示 TDoc 语法、类型绑定、值范围或 host 写入配置错误，无法安全继续。除常规 `Message` 外，还提供源名称、行/列和数据路径信息，供配置 UI 和日志使用。

此异常由 `TypedDocumentSerializer` 和 `AuroraTypedDocument` 抛出；脚本侧的 `TDoc.parse` 和 `TDoc.stringify` 会将其转换为 `AuroraRuntimeException`。

## 快速参考

```csharp
// Given a configured AuroraEngine named engine:
using System;

try
{
    _ = TypedDocumentSerializer.Deserialize(
        engine,
        "Object { Int8Array bytes [0, 255] }");
}
catch (TypedDocumentException error)
{
    Console.WriteLine($"{error.SourceName} {error.Line}:{error.Column} {error.DataPath}");
    Console.WriteLine(error.Message);
}
```

## 属性

### `SourceName`

```csharp
string SourceName
```

返回诊断源名称。直接文本 API 默认为 `"<tdoc>"`；`ReadFile` 自动使用文件路径作为源。

**参数**

无。

**返回值**

源名称。

**简单示例**

```csharp
Console.WriteLine(error.SourceName); // <tdoc>
```

### `Line`

```csharp
int Line
```

返回从 1 开始的行号。文本产生的语法或绑定错误大于零；仅在写入配置时发现的错误可能为 `0`。

**参数**

无。

**返回值**

从 1 开始的行号，或 `0`。

**简单示例**

```csharp
if (error.Line > 0)
{
    Console.WriteLine($"Line {error.Line}");
}
```

### `Column`

```csharp
int Column
```

返回从 1 开始的列号。行为与 `Line` 相同：写入配置错误可能报告 `0`。

**参数**

无。

**返回值**

从 1 开始的列号，或 `0`。

**简单示例**

```csharp
Console.WriteLine($"Column {error.Column}");
```

### `DataPath`

```csharp
string DataPath
```

返回相对于根值的数据路径。根为 `$`，对象属性使用 `.name`，数组元素使用 `[index]`。

**参数**

无。

**返回值**

TDoc 数据路径。

**简单示例**

```csharp
if (error.DataPath == "$.bytes[1]")
{
    Console.WriteLine("The second byte is invalid.");
}
```

## 错误处理指南

显示 `Message` 时保留 `SourceName`、`Line`、`Column` 和 `DataPath`，而不是仅显示底层异常文本。
捕获此错误后，不要通过反射或备用别名重试 CLR/CIL 类型；应修复 host 注册或文档契约。
文件、权限、编码和流错误不属于此类型，应作为相应的 .NET I/O 异常处理。

## 相关 API

- [INativeTypedDocument](API-Host-INativeTypedDocument)
- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
