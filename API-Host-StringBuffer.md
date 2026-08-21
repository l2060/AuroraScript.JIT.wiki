# StringBuffer

Runtime string builder object that hosts may receive from scripts or create directly.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Runtime string builder object that hosts may receive from scripts or create directly.

## Quick Reference

A minimal use of `StringBuffer`.

```csharp
var buffer = new StringBuffer("Aurora");

Console.WriteLine(buffer.Length); // 6
buffer.Release();
```

## Constructors

### `StringBuffer()`

Creates a `StringBuffer` instance.

```csharp
StringBuffer()
```

**Parameters**

None.

**Returns**

A new `StringBuffer` instance.

### `StringBuffer(string initialValue)`

Creates a `StringBuffer` instance.

```csharp
StringBuffer(string initialValue)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `initialValue` | `string` | Yes | Initial buffer content. |

**Returns**

A new `StringBuffer` instance.

## Properties

### `Length`

```csharp
int Length
```

**Parameters**

None.

**Returns**

Returns `int`.

## Methods

### `Release`

```csharp
void Release()
```

**Parameters**

None.

**Returns**

None.

### `ToString`

```csharp
string ToString()
```

**Parameters**

None.

**Returns**

Returns `string`.
