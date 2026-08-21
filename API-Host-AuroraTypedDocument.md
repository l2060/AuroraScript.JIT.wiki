# AuroraTypedDocument

Engine-bound TDoc helper for serializing script values as text, files, and streams.

Namespace: `AuroraScript.Runtime.Serialization`. Kind: class. Applies to **4.0.0**.

[Back to .NET Host API Reference](API-Host-Reference) · [TDoc Format](Typed-Document)

## Overview

`AuroraTypedDocument` is a host helper bound to one `AuroraEngine`. It adds file and `Stream` I/O on top of [TypedDocumentSerializer](API-Host-TypedDocumentSerializer) text serialization.

Binding an engine is essential: the engine supplies `DateTimeFormat` and determines which CLR/CIL types and aliases TDoc may read or write.

Create and reuse one instance when a host repeatedly reads or writes TDoc configuration, snapshots, or messages; use [TypedDocumentSerializer](API-Host-TypedDocumentSerializer) for a one-off text conversion.

> [!NOTE]
> File and stream helpers use UTF-8 without a BOM by default. Stream helpers leave caller-owned streams open by default, so the caller retains their lifecycle.

## Quick Reference

A minimal use of `AuroraTypedDocument`.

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

## Constructors

### `AuroraTypedDocument`

```csharp
AuroraTypedDocument(AuroraEngine engine, TypedDocumentOptions options = null)
```

Creates an engine-bound helper.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `engine` | `AuroraEngine` | Yes | AuroraScript engine used for date formatting and the CLR/CIL registry. Cannot be `null`. |
| `options` | `TypedDocumentOptions` | No | Default TDoc options. Per-operation `options` take precedence. |

**Returns**

A new `AuroraTypedDocument` instance.

```csharp
var tdoc = new AuroraTypedDocument(
    engine,
    new TypedDocumentOptions { Indented = false });
```

## Properties

### `Engine`

```csharp
AuroraEngine Engine
```

Returns the engine bound at construction.

**Parameters**

None.

**Returns**

Returns `AuroraEngine`.

```csharp
var format = tdoc.Engine.Options.Runtime.DateTimeFormat;
```

### `Options`

```csharp
TypedDocumentOptions Options
```

Returns the helper's default options.

**Parameters**

None.

**Returns**

Returns `TypedDocumentOptions`.

**Behavior**

The record is immutable; create a new helper or pass new per-call options to change configuration.

```csharp
var emitTypes = tdoc.Options.EmitTypeNames;
```

## Methods

### `Serialize`

```csharp
string Serialize(ScriptDatum value, TypedDocumentOptions options = null)
```

Writes a value as a TDoc string.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `ScriptDatum` | Yes | AuroraScript value to serialize. |
| `options` | `TypedDocumentOptions` | No | Per-write options; `Options` is used when `null`. |

**Returns**

TDoc text.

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

Reads TDoc text as `ScriptDatum`.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `text` | `string` | Yes | Complete TDoc text. Cannot be `null`. |
| `options` | `TypedDocumentOptions` | No | Per-read options; `Options` is used when `null`. |

**Returns**

Parsed `ScriptDatum`.

**Behavior**

Using `ScriptDatum` preserves root Number, String, Boolean, and `null` values without forcing object wrapping.

```csharp
var value = tdoc.Deserialize("Int8Array [-1, 0, 1]");
var bytes = (ScriptInt8Array)value.Object;
```

### `WriteFile`

```csharp
void WriteFile(string path, ScriptDatum value, TypedDocumentOptions options = null, Encoding encoding = null)
```

Serializes a value and overwrites a file.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `path` | `string` | Yes | Target file path. Its parent directory must already exist. |
| `value` | `ScriptDatum` | Yes | AuroraScript value to write. |
| `options` | `TypedDocumentOptions` | No | Per-write options. |
| `encoding` | `Encoding` | No | Text encoding; UTF-8 without a BOM is used when `null`. |

**Returns**

None.

```csharp
tdoc.WriteFile("settings.tdoc", ScriptDatum.FromString("Aurora"));
```

### `ReadFile`

```csharp
ScriptDatum ReadFile(string path, TypedDocumentOptions options = null, Encoding encoding = null)
```

Reads an entire file and parses TDoc.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `path` | `string` | Yes | File path to read. |
| `options` | `TypedDocumentOptions` | No | Per-read options. |
| `encoding` | `Encoding` | No | Text encoding; UTF-8 without a BOM is used when `null`. |

**Returns**

Parsed `ScriptDatum`.

**Behavior**

A read error automatically uses the file path as its source.

```csharp
var settings = tdoc.ReadFile("settings.tdoc");
```

### `WriteStream`

```csharp
void WriteStream(Stream stream, ScriptDatum value, TypedDocumentOptions options = null, Encoding encoding = null, bool leaveOpen = true)
```

Serializes a value and writes it to a stream.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `stream` | `Stream` | Yes | Writable target stream. Cannot be `null`. |
| `value` | `ScriptDatum` | Yes | AuroraScript value to write. |
| `options` | `TypedDocumentOptions` | No | Per-write options. |
| `encoding` | `Encoding` | No | Text encoding; UTF-8 without a BOM is used when `null`. |
| `leaveOpen` | `bool` | No | Whether to keep the stream open after the operation. Defaults to `true`. |

**Returns**

None.

**Behavior**

The internal `StreamWriter` flushes before completion.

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

Reads the remaining text from the current stream position and parses TDoc.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `stream` | `Stream` | Yes | Readable source stream. Cannot be `null`. |
| `options` | `TypedDocumentOptions` | No | Per-read options. |
| `encoding` | `Encoding` | No | Default text encoding; a detected BOM takes precedence. |
| `leaveOpen` | `bool` | No | Whether to keep the stream open after the operation. Defaults to `true`. |

**Returns**

Parsed `ScriptDatum`.

**Behavior**

Reading supports BOM detection.

```csharp
using System;
using System.IO;
using System.Text;

using var stream = new MemoryStream(Encoding.UTF8.GetBytes("String \"Aurora\""));
var value = tdoc.ReadStream(stream);
Console.WriteLine(value); // Aurora
```

## Exceptions and Boundaries

- While reading, text syntax, type binding, and range problems produce [TypedDocumentException](API-Host-TypedDocumentException). While writing, unrepresentable values such as functions, unregistered CLR/CIL objects, and circular or shared references follow TDoc's skippable-value rules and do not independently cause an exception.
- File and stream I/O exceptions come directly from .NET, such as `FileNotFoundException`, `DirectoryNotFoundException`, or `NotSupportedException`.
- This type does not create directories or handle locks, transactions, or concurrency coordination; the host handles those at its I/O boundary.

## Related APIs

- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
- [TDoc Script API](API-TDoc)
