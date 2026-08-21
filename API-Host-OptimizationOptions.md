# OptimizationOptions

Compile-time optimization switches

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`OptimizationOptions` controls optimization level, same-module direct calls, module-constant inlining, and script stack traces. Set it through `EngineOptions.WithOptimization`.

## Properties

### `Default`

```csharp
static readonly OptimizationOptions Default
```

**Parameters**

None.

**Returns**

Returns `OptimizationOptions`.

**Example**

```csharp
var value = OptimizationOptions.Default;
```

### `Level`

```csharp
OptimizeOptions Level
```

**Parameters**

None.

**Returns**

Returns `OptimizeOptions`.

### `EnableAutoModuleDirectCall`

```csharp
bool EnableAutoModuleDirectCall
```

**Parameters**

None.

**Returns**

Returns `bool`.

### `EnableModuleConstInlining`

```csharp
bool EnableModuleConstInlining
```

**Parameters**

None.

**Returns**

Returns `bool`.

### `StackTrace`

```csharp
bool StackTrace
```

**Parameters**

None.

**Returns**

Returns `bool`.
