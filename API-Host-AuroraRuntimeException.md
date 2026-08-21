# AuroraRuntimeException

Runtime exception with script-level stack trace information.

Namespace: `AuroraScript`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`AuroraRuntimeException` is raised when executing compiled script code fails. Beyond the usual CLR exception data, it exposes the failing module, the script line, and the script-level call stack as [AuroraStackTrace](API-Host-AuroraStackTrace) frames, so a host can report an error in script terms instead of CLR terms.

> [!TIP]
> Catch [AuroraCompilationException](API-Host-AuroraCompilationException) for compile diagnostics and `AuroraRuntimeException` for script stack traces.

## Quick Reference

A minimal use of `AuroraRuntimeException`.

```csharp
try
{
    domain.Execute("MAIN", "run");
}
catch (AuroraRuntimeException ex)
{
    Console.Error.WriteLine($"{ex.ModuleName}:{ex.LineNumber}");
}
```

## Constructors

### `AuroraRuntimeException`

```csharp
AuroraRuntimeException(Exception ex, IReadOnlyList<AuroraStackTrace> stackTrace)
AuroraRuntimeException(string message)
AuroraRuntimeException(ScriptError error)
```

Creates a runtime exception from an underlying exception with script frames, a plain message, or a script `ScriptError` value.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `ex` | `Exception` | Yes | Underlying exception to wrap. Required by the first overload. |
| `stackTrace` | `IReadOnlyList<AuroraStackTrace>` | Yes | Script stack frames captured at failure. Required by the first overload. |
| `message` | `string` | Yes | Error description. Required by the second overload. |
| `error` | `ScriptError` | Yes | Script error value. Required by the third overload. |

**Returns**

A new `AuroraRuntimeException` instance.

```csharp
throw new AuroraRuntimeException("Script execution was rejected by the host.");
```

## Fields

### `ModuleName`

```csharp
string ModuleName
```

Module the failure was attributed to.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(ex.ModuleName);
```

### `LineNumber`

```csharp
int LineNumber
```

Script line the failure was attributed to.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.Error.WriteLine($"{ex.ModuleName}:{ex.LineNumber}");
```

### `StackTrace`

```csharp
IReadOnlyList<AuroraStackTrace> StackTrace
```

Script-level call stack captured when the failure occurred.

**Parameters**

None.

**Returns**

Returns `IReadOnlyList<AuroraStackTrace>`.

**Behavior**

Frames are script frames, not CLR frames; use `ToString()` on each frame for a display line.

```csharp
foreach (var frame in ex.StackTrace)
    Console.Error.WriteLine(frame);
```

## Methods

### `ToString`

```csharp
string ToString()
```

Formats the exception and its script stack trace as displayable text.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(ex.ToString());
```
