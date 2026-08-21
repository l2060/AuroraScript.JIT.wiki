# AuroraStackTrace

Single script stack frame.

Namespace: `AuroraScript.Runtime`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`AuroraStackTrace` describes one frame of a script-level call stack: the script file, the method, and the line. Hosts normally read frames from [AuroraRuntimeException](API-Host-AuroraRuntimeException).`StackTrace` rather than constructing them, but the constructor is public so a host can synthesize frames for its own error reporting.

## Quick Reference

A minimal use of `AuroraStackTrace`.

```csharp
var frame = new AuroraStackTrace(
    "scripts/main.as",
    "main",
    12);

Console.WriteLine(frame);
```

## Constructors

### `AuroraStackTrace`

```csharp
AuroraStackTrace(string path, string method, int line)
```

Creates a script stack frame.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `path` | `string` | Yes | Script path the frame belongs to. |
| `method` | `string` | Yes | Script method name. |
| `line` | `int` | Yes | Script line number. |

**Returns**

A new `AuroraStackTrace` instance.

```csharp
var frame = new AuroraStackTrace("scripts/main.as", "run", 12);
```

## Fields

### `FileName`

```csharp
string FileName
```

File name portion of the frame path.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.WriteLine(frame.FileName);
```

### `FullPath`

```csharp
string FullPath
```

Full script path of the frame.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.WriteLine(frame.FullPath);
```

### `Method`

```csharp
string Method
```

Script method name of the frame.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.WriteLine(frame.Method);
```

### `Line`

```csharp
int Line
```

Script line number of the frame.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.WriteLine($"{frame.FileName}:{frame.Line}");
```

## Methods

### `ToString`

```csharp
string ToString()
```

Formats the frame as a displayable stack line.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
foreach (var frame in ex.StackTrace)
    Console.Error.WriteLine(frame.ToString());
```
