# AuroraTypedDocument

绑定到引擎的 TDoc 辅助类，用于将脚本值序列化为文本、文件和流。

命名空间：`AuroraScript.Runtime.Serialization`。类型：class。适用于 **4.0.0**。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [TDoc 格式](Typed-Document)

## 概述

`AuroraTypedDocument` 是绑定到一个 `AuroraEngine` 的宿主辅助类。它在 [TypedDocumentSerializer](API-Host-TypedDocumentSerializer) 文本序列化之上增加了文件和 `Stream` I/O。

绑定引擎至关重要：引擎提供 `DateTimeFormat`，并决定 TDoc 可以读取或写入哪些 CLR/CIL 类型和别名。

当宿主反复读取或写入 TDoc 配置、快照或消息时，创建并复用一个实例；对于一次性文本转换，使用 [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)。

> [!NOTE]
> 文件和流辅助方法默认使用不带 BOM 的 UTF-8。流辅助方法默认保持调用方拥有的流处于打开状态，因此调用方保留其生命周期。

## 快速参考

`AuroraTypedDocument` 的最小用法。

```csharp
using AuroraScript;
using AuroraScript.Runtime;
using AuroraScript.Runtime.Serialization;
using AuroraScript.Runtime.Types;

var engine = new AuroraEngine(EngineOptions.Default);
var tdoc = new AuroraTypedDocument(engine);

var root = new ScriptObject();
root.Define("name", ScriptDatum.FromString("Aurora"));

tdoc.WriteFile("settings.tdoc", ScriptDatum.FromObject(root));
var restored = tdoc.ReadFile("settings.tdoc");
```

## 构造函数

### `AuroraTypedDocument`

```csharp
AuroraTypedDocument(AuroraEngine engine, TypedDocumentOptions options = null)
```

创建绑定到引擎的辅助类。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `engine` | `AuroraEngine` | 是 | 用于日期格式化和 CLR/CIL 注册表的 AuroraScript 引擎。不能为 `null`。 |
| `options` | `TypedDocumentOptions` | 否 | 默认 TDoc 选项。每次操作的 `options` 优先。 |

**返回值**

新的 `AuroraTypedDocument` 实例。

```csharp
var tdoc = new AuroraTypedDocument(
    engine,
    new TypedDocumentOptions { Indented = false });
```

## 属性

### `Engine`

```csharp
AuroraEngine Engine
```

返回构造时绑定的引擎。

**参数**

无。

**返回值**

返回 `AuroraEngine`。

```csharp
var format = tdoc.Engine.Options.Runtime.DateTimeFormat;
```

### `Options`

```csharp
TypedDocumentOptions Options
```

返回辅助类的默认选项。

**参数**

无。

**返回值**

返回 `TypedDocumentOptions`。

**行为**

该 record 是不可变的；要更改配置，请创建新辅助类或在每次调用时传入新选项。

```csharp
var emitTypes = tdoc.Options.EmitTypeNames;
```

## 方法

### `Serialize`

```csharp
string Serialize(ScriptDatum value, TypedDocumentOptions options = null)
```

将值写入 TDoc 字符串。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ScriptDatum` | 是 | 要序列化的 AuroraScript 值。 |
| `options` | `TypedDocumentOptions` | 否 | 每次写入的选项；为 `null` 时使用 `Options`。 |

**返回值**

TDoc 文本。

```csharp
var text = tdoc.Serialize(
    ScriptDatum.FromNumber(42.5),
    new TypedDocumentOptions { Indented = false });
// 42.5
```

### `Deserialize`

```csharp
ScriptDatum Deserialize(string text, TypedDocumentOptions options = null)
```

将 TDoc 文本读取为 `ScriptDatum`。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `text` | `string` | 是 | 完整的 TDoc 文本。不能为 `null`。 |
| `options` | `TypedDocumentOptions` | 否 | 每次读取的选项；为 `null` 时使用 `Options`。 |

**返回值**

解析后的 `ScriptDatum`。

**行为**

使用 `ScriptDatum` 可保留根 Number、String、Boolean 和 `null` 值，而无需强制对象包装。

```csharp
var value = tdoc.Deserialize("Int8Array [-1, 0, 1]");
var bytes = (ScriptInt8Array)value.Object;
```

### `WriteFile`

```csharp
void WriteFile(string path, ScriptDatum value, TypedDocumentOptions options = null, Encoding encoding = null)
```

序列化值并覆盖文件。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `path` | `string` | 是 | 目标文件路径。其父目录必须已存在。 |
| `value` | `ScriptDatum` | 是 | 要写入的 AuroraScript 值。 |
| `options` | `TypedDocumentOptions` | 否 | 每次写入的选项。 |
| `encoding` | `Encoding` | 否 | 文本编码；为 `null` 时使用不带 BOM 的 UTF-8。 |

**返回值**

无。

```csharp
tdoc.WriteFile("settings.tdoc", ScriptDatum.FromString("Aurora"));
```

### `ReadFile`

```csharp
ScriptDatum ReadFile(string path, TypedDocumentOptions options = null, Encoding encoding = null)
```

读取整个文件并解析 TDoc。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `path` | `string` | 是 | 要读取的文件路径。 |
| `options` | `TypedDocumentOptions` | 否 | 每次读取的选项。 |
| `encoding` | `Encoding` | 否 | 文本编码；为 `null` 时使用不带 BOM 的 UTF-8。 |

**返回值**

解析后的 `ScriptDatum`。

**行为**

读取错误会自动使用文件路径作为其源。

```csharp
var settings = tdoc.ReadFile("settings.tdoc");
```

### `WriteStream`

```csharp
void WriteStream(Stream stream, ScriptDatum value, TypedDocumentOptions options = null, Encoding encoding = null, bool leaveOpen = true)
```

序列化值并写入流。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `stream` | `Stream` | 是 | 可写的目标流。不能为 `null`。 |
| `value` | `ScriptDatum` | 是 | 要写入的 AuroraScript 值。 |
| `options` | `TypedDocumentOptions` | 否 | 每次写入的选项。 |
| `encoding` | `Encoding` | 否 | 文本编码；为 `null` 时使用不带 BOM 的 UTF-8。 |
| `leaveOpen` | `bool` | 否 | 操作完成后是否保持流打开。默认为 `true`。 |

**返回值**

无。

**行为**

内部 `StreamWriter` 在完成前会刷新。

```csharp
using System.IO;

using var stream = new MemoryStream();
tdoc.WriteStream(stream, ScriptDatum.FromBoolean(true));
stream.Position = 0; // stream remains open by default
```

### `ReadStream`

```csharp
ScriptDatum ReadStream(Stream stream, TypedDocumentOptions options = null, Encoding encoding = null, bool leaveOpen = true)
```

从当前流位置读取剩余文本并解析 TDoc。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `stream` | `Stream` | 是 | 可读源流。不能为 `null`。 |
| `options` | `TypedDocumentOptions` | 否 | 每次读取的选项。 |
| `encoding` | `Encoding` | 否 | 默认文本编码；检测到的 BOM 优先。 |
| `leaveOpen` | `bool` | 否 | 操作完成后是否保持流打开。默认为 `true`。 |

**返回值**

解析后的 `ScriptDatum`。

**行为**

读取支持 BOM 检测。

```csharp
using System;
using System.IO;
using System.Text;

using var stream = new MemoryStream(Encoding.UTF8.GetBytes("String \"Aurora\""));
var value = tdoc.ReadStream(stream);
Console.WriteLine(value); // Aurora
```

## 异常与边界

- 读取时，文本语法、类型绑定和范围问题会产生 [TypedDocumentException](API-Host-TypedDocumentException)。写入时，无法表示的值（如函数、未注册的 CLR/CIL 对象以及循环或共享引用）遵循 TDoc 的可跳过值规则，不会单独引发异常。
- 文件和流 I/O 异常直接来自 .NET，例如 `FileNotFoundException`、`DirectoryNotFoundException` 或 `NotSupportedException`。
- 此类型不会创建目录，也不处理锁、事务或并发协调；宿主在其 I/O 边界处处理这些。

## 相关 API

- [INativeTypedDocument](API-Host-INativeTypedDocument)
- [TypedDocumentOutput](API-Host-TypedDocumentOutput)
- [TypedDocumentInput](API-Host-TypedDocumentInput)
- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
- [TDoc 脚本 API](API-TDoc)
