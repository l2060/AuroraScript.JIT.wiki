# ScriptSourceReference

Stable identity returned by a resolver after an import/include path is resolved.

Namespace: `AuroraScript.Core`. Kind: struct.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Stable identity returned by a resolver after an import/include path is resolved.

## Quick Reference

A minimal use of `ScriptSourceReference`.

```csharp
var reference = new ScriptSourceReference(
    "mem://app/",
    "main.as");

Console.WriteLine(reference.FullPath); // mem://app/main.as
```

## Constructors

### `ScriptSourceReference(string baseDirectory, string fullPath)`

Creates a `ScriptSourceReference` instance.

```csharp
ScriptSourceReference(string baseDirectory, string fullPath)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `baseDirectory` | `string` | Yes | Resolver root associated with the source reference. |
| `fullPath` | `string` | Yes | Normalized absolute path or virtual source identifier. |

**Returns**

A new `ScriptSourceReference` instance.

### `ScriptSourceReference(string baseDirectory, string fullPath, string modulePath)`

Creates a `ScriptSourceReference` instance.

```csharp
ScriptSourceReference(string baseDirectory, string fullPath, string modulePath)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `baseDirectory` | `string` | Yes | Resolver root associated with the source reference. |
| `fullPath` | `string` | Yes | Normalized absolute path or virtual source identifier. |
| `modulePath` | `string` | Yes | Module-relative path used by compiler and runtime names. |

**Returns**

A new `ScriptSourceReference` instance.

## Properties

### `BaseDirectory`

Resolver root that should read this reference.

```csharp
string BaseDirectory
```

**Parameters**

None.

**Returns**

Returns `string`.

### `FullPath`

Normalized absolute file path or virtual source identifier.

```csharp
string FullPath
```

**Parameters**

None.

**Returns**

Returns `string`.

### `ModulePath`

Module-relative path used by compiler/runtime names.

```csharp
string ModulePath
```

**Parameters**

None.

**Returns**

Returns `string`.
