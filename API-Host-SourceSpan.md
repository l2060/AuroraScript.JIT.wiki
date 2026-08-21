# SourceSpan

Source location range used by diagnostics.

Namespace: `AuroraScript.Compiler`. Kind: struct.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Source location range used by diagnostics.

## Quick Reference

A minimal use of `SourceSpan`.

```csharp
var span = new SourceSpan
{
    FileName = "main.as",
    StartLine = 1,
    StartColumn = 1,
    EndLine = 1,
    EndColumn = 10
};

Console.WriteLine(span);
```

## Properties

### `None`

```csharp
static readonly SourceSpan None
```

**Parameters**

None.

**Returns**

Returns `SourceSpan`.

```csharp
var noLocation = SourceSpan.None;
```

### `StartLine`

```csharp
int StartLine
```

**Parameters**

None.

**Returns**

Returns `int`.

### `StartColumn`

```csharp
int StartColumn
```

**Parameters**

None.

**Returns**

Returns `int`.

### `EndLine`

```csharp
int EndLine
```

**Parameters**

None.

**Returns**

Returns `int`.

### `EndColumn`

```csharp
int EndColumn
```

**Parameters**

None.

**Returns**

Returns `int`.

### `Offset`

```csharp
int Offset
```

**Parameters**

None.

**Returns**

Returns `int`.

### `Length`

```csharp
int Length
```

**Parameters**

None.

**Returns**

Returns `int`.

### `FileName`

```csharp
string FileName
```

**Parameters**

None.

**Returns**

Returns `string`.

## Methods

### `ToString`

```csharp
string ToString()
```

**Parameters**

None.

**Returns**

Returns `string`.
