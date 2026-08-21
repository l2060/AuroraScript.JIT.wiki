# AuroraCompilationException

Exception containing one or more script compilation diagnostics.

Namespace: `AuroraScript`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`AuroraCompilationException` is thrown when compilation fails. It aggregates every [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic) produced by the compiler, and surfaces the first diagnostic's file, line, and column directly on the exception so a host can log a single location without walking the list.

> [!TIP]
> Catch `AuroraCompilationException` for compile diagnostics and [AuroraRuntimeException](API-Host-AuroraRuntimeException) for script stack traces.

## Quick Reference

A minimal use of `AuroraCompilationException`.

```csharp
try
{
    await engine.BuildAsync("main.as");
}
catch (AuroraCompilationException ex)
{
    foreach (var diagnostic in ex.Diagnostics)
        Console.Error.WriteLine(diagnostic);
}
```

## Constructors

### `AuroraCompilationException`

```csharp
AuroraCompilationException(IEnumerable<AuroraCompilationDiagnostic> diagnostics)
```

Creates a compilation exception from a diagnostic sequence.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `diagnostics` | `IEnumerable<AuroraCompilationDiagnostic>` | Yes | Diagnostics to aggregate on the exception. |

**Returns**

A new `AuroraCompilationException` instance.

```csharp
throw new AuroraCompilationException(diagnostics);
```

## Properties

### `Diagnostics`

```csharp
IReadOnlyList<AuroraCompilationDiagnostic> Diagnostics
```

All diagnostics carried by this exception.

**Parameters**

None.

**Returns**

Returns `IReadOnlyList<AuroraCompilationDiagnostic>`.

```csharp
foreach (var diagnostic in ex.Diagnostics)
    Console.Error.WriteLine(diagnostic.Message);
```

### `Count`

```csharp
int Count
```

Number of diagnostics carried by this exception.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.Error.WriteLine($"{ex.Count} compilation error(s)");
```

### `FirstDiagnostic`

```csharp
AuroraCompilationDiagnostic FirstDiagnostic
```

First diagnostic in the list, useful for a single-line summary.

**Parameters**

None.

**Returns**

Returns `AuroraCompilationDiagnostic`.

```csharp
Console.Error.WriteLine(ex.FirstDiagnostic);
```

### `FileName`

```csharp
string FileName
```

Source file name reported for the exception.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(ex.FileName);
```

### `LineNumber`

```csharp
int LineNumber
```

Line reported for the exception.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.Error.WriteLine(ex.LineNumber);
```

### `ColumnNumber`

```csharp
int ColumnNumber
```

Column reported for the exception.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.Error.WriteLine($"{ex.FileName}:{ex.LineNumber}:{ex.ColumnNumber}");
```

## Methods

### `ToString`

```csharp
string ToString()
```

Formats the exception and its diagnostics as displayable text.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(ex.ToString());
```
