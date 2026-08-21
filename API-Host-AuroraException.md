# AuroraException

Base exception for AuroraScript engine operations.

Namespace: `AuroraScript`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`AuroraException` is the root of the AuroraScript exception hierarchy. Catching it covers both compile-time and run-time engine failures, including [AuroraCompilationException](API-Host-AuroraCompilationException) and [AuroraRuntimeException](API-Host-AuroraRuntimeException).

> [!TIP]
> Catch the specific derived type when the host needs diagnostics or script stack frames; catch `AuroraException` only for a general engine-failure boundary.

## Quick Reference

A minimal use of `AuroraException`.

```csharp
try
{
    await engine.BuildAsync("main.as");
}
catch (AuroraException ex)
{
    Console.Error.WriteLine(ex.Message);
}
```

## Constructors

### `AuroraException`

```csharp
AuroraException()
AuroraException(string message)
AuroraException(string message, Exception innerException)
```

Creates a base engine exception with an optional message and inner exception.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `message` | `string` | No | Error description. Omitted by the parameterless overload. |
| `innerException` | `Exception` | No | Underlying exception to wrap. |

**Returns**

A new `AuroraException` instance.

```csharp
throw new AuroraException("Engine configuration is invalid.");
```
