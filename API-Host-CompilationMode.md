# CompilationMode

Controls how generated code is emitted and loaded.

Namespace: `AuroraScript`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`CompilationMode` selects the emit strategy for compiled scripts. Set it through `EngineOptions.WithCompiler`, either as `builder.Mode` or `builder.WithMode(...)`.

## Quick Reference

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.Mode = CompilationMode.Dynamic);
```

## Values

| Value | Description |
|---|---|
| `Persistence` | Persists compiled assembly output to a file or stream and can save DLL/PDB. |
| `OnlyRun` | Compiles and runs in memory only and does not provide standard PDB debugging. |
| `Dynamic` | Compiles to a dynamic method for ordinary high-performance execution. |

### `CompilationMode.Persistence`

Persists compiled assembly output to a file or stream and can save DLL/PDB.

```csharp
var value = CompilationMode.Persistence;
```

### `CompilationMode.OnlyRun`

Compiles and runs in memory only and does not provide standard PDB debugging.

```csharp
var value = CompilationMode.OnlyRun;
```

### `CompilationMode.Dynamic`

Compiles to a dynamic method for ordinary high-performance execution.

```csharp
var value = CompilationMode.Dynamic;
```
