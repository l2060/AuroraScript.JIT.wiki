# ScriptSourceQuery

Query options used by GetAllSourcesAsync.

Namespace: `AuroraScript.Source`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Query options used by GetAllSourcesAsync.

## Quick Reference

A minimal use of `ScriptSourceQuery`.

```csharp
var query = new ScriptSourceQuery(".as", Encoding.UTF8);

Console.WriteLine(query.Extension); // .as
```

## Properties

### `Encoding`

```csharp
Encoding Encoding
```

**Parameters**

None.

**Returns**

A new `ScriptSourceQuery` instance.

### `Extension`

```csharp
string Extension
```

**Parameters**

None.

**Returns**

Returns `string`.

## Constructors

### `ScriptSourceQuery(string extension, Encoding encoding = null)`

Creates a `ScriptSourceQuery` instance.

```csharp
ScriptSourceQuery(string extension, Encoding encoding = null)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `extension` | `string` | Yes | Script file extension used by the resolution operation. |
| `encoding` | `Encoding` | No | Text encoding, or `null` to use the default. |

**Returns**

A new `ScriptSourceQuery` instance.
