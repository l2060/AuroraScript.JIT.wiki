# OptimizeOptions

Controls debug-friendly or optimized code generation.

Namespace: `AuroraScript`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Controls debug-friendly or optimized code generation.

## Values

### `OptimizeOptions.Debug`

Disables inlining and JIT optimization; with Persistence it supports full debugging symbols.

```csharp
var value = OptimizeOptions.Debug;
```

### `OptimizeOptions.Release`

Enables inlining and JIT optimization for higher runtime performance.

```csharp
var value = OptimizeOptions.Release;
```
