# ScriptResolveContext

Context used by ResolveAsync when resolving import/include paths.

Namespace: `AuroraScript.Source`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Context used by ResolveAsync when resolving import/include paths.

## Quick Reference

A minimal use of `ScriptResolveContext`.

```csharp
var context = new ScriptResolveContext(".as");

Console.WriteLine(context.Extension); // .as
```

## Properties

### `Encoding`

```csharp
Encoding Encoding
```

**Parameters**

None.

**Returns**

A new `ScriptResolveContext` instance.

### `Extension`

```csharp
string Extension
```

**Parameters**

None.

**Returns**

Returns `string`.

## Constructors

### `ScriptResolveContext(string extension, Encoding encoding = null)`

Creates a `ScriptResolveContext` instance.

```csharp
ScriptResolveContext(string extension, Encoding encoding = null)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `extension` | `string` | Yes | Script file extension used by the resolution operation. |
| `encoding` | `Encoding` | No | Text encoding, or `null` to use the default. |

**Returns**

A new `ScriptResolveContext` instance.
