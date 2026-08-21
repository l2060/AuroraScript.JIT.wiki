# AuroraCompilationDiagnostic

Single script compilation diagnostic exposed to hosts.

Namespace: `AuroraScript`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`AuroraCompilationDiagnostic` carries one compilation problem reported by the compiler: a message and the source location it belongs to. Hosts normally reach diagnostics through [AuroraCompilationException](API-Host-AuroraCompilationException), which exposes the full list plus the first entry.

`Location` is the authoritative range; `FileName`, `LineNumber`, and `ColumnNumber` are display-friendly projections of it.

## Quick Reference

A minimal use of `AuroraCompilationDiagnostic`.

```csharp
try
{
    await engine.BuildAsync("main.as");
}
catch (AuroraCompilationException ex)
{
    var diagnostic = ex.FirstDiagnostic;
    Console.Error.WriteLine($"{diagnostic.FileName}:{diagnostic.LineNumber}");
}
```

## Properties

### `Message`

```csharp
string Message
```

Diagnostic text describing the compilation problem.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(diagnostic.Message);
```

### `Location`

```csharp
SourceSpan Location
```

Source range the diagnostic points at.

**Parameters**

None.

**Returns**

Returns `SourceSpan`.

**Behavior**

`Location` is a [SourceSpan](API-Host-SourceSpan) and can be `SourceSpan.None` when the compiler has no usable range.

```csharp
var span = diagnostic.Location;
Console.Error.WriteLine($"{span.StartLine}:{span.StartColumn}");
```

### `FileName`

```csharp
string FileName
```

Source file name reported for the diagnostic.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(diagnostic.FileName);
```

### `LineNumber`

```csharp
int LineNumber
```

Line the diagnostic points at.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.Error.WriteLine(diagnostic.LineNumber);
```

### `ColumnNumber`

```csharp
int ColumnNumber
```

Column the diagnostic points at.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.Error.WriteLine(diagnostic.ColumnNumber);
```

## Methods

### `ToString`

```csharp
string ToString()
```

Formats the diagnostic as displayable text.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.Error.WriteLine(diagnostic.ToString());
```
