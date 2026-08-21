# OptimizationOptionsBuilder

Mutable builder used by EngineOptions.WithOptimization.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Mutable builder used by `EngineOptions.WithOptimization`.

## Quick Reference

```csharp
var options = EngineOptions.Default.WithOptimization(builder => builder.WithLevel(OptimizeOptions.Release).WithStackTrace(true));
```

## Constructors

### `OptimizationOptionsBuilder(OptimizationOptions options)`

Initializes the builder from existing immutable options.

```csharp
OptimizationOptionsBuilder(OptimizationOptions options)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `options` | `OptimizationOptions` | Yes | Options copied into the mutable builder. |

**Returns**

A new builder instance.

## Properties

### `Level`

Gets or sets the optimization level.

```csharp
OptimizeOptions Level
```

**Parameters**

None.

**Returns**

Returns `OptimizeOptions`.

### `AutoModuleDirectCall`

Gets or sets automatic direct calls between modules.

```csharp
bool AutoModuleDirectCall
```

**Parameters**

None.

**Returns**

Returns `bool`.

### `ModuleConstInlining`

Gets or sets module-constant inlining.

```csharp
bool ModuleConstInlining
```

**Parameters**

None.

**Returns**

Returns `bool`.

### `StackTrace`

Gets or sets stack-trace generation.

```csharp
bool StackTrace
```

**Parameters**

None.

**Returns**

Returns `bool`.

## Methods

### `WithLevel`

Sets `Level` and returns this builder for chaining.

```csharp
OptimizationOptionsBuilder WithLevel(OptimizeOptions value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `OptimizeOptions` | Yes | New value for the optimization level. |

**Returns**

Returns `OptimizationOptionsBuilder`.

### `WithAutoModuleDirectCall`

Sets `AutoModuleDirectCall` and returns this builder for chaining.

```csharp
OptimizationOptionsBuilder WithAutoModuleDirectCall(bool value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `bool` | Yes | New value for automatic direct calls between modules. |

**Returns**

Returns `OptimizationOptionsBuilder`.

### `WithModuleConstInlining`

Sets `ModuleConstInlining` and returns this builder for chaining.

```csharp
OptimizationOptionsBuilder WithModuleConstInlining(bool value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `bool` | Yes | New value for module-constant inlining. |

**Returns**

Returns `OptimizationOptionsBuilder`.

### `WithStackTrace`

Sets `StackTrace` and returns this builder for chaining.

```csharp
OptimizationOptionsBuilder WithStackTrace(bool value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `bool` | Yes | New value for stack-trace generation. |

**Returns**

Returns `OptimizationOptionsBuilder`.
