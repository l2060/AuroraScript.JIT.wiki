# EngineOptions

Immutable root configuration for compiler, runtime, optimization, output, and opt-in native modules.

Namespace: `AuroraScript`. Kind: record.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`EngineOptions` is an immutable record. Start from `Default` and call the `With...` methods; each callback modifies only its builder and returns new options without changing the original.

Read the frozen child records through `Runtime`, `Compiler`, `Optimization`, and `Output`. Native capabilities are held separately in `BuiltIns` and are empty by default.

## Quick Reference

A minimal use of `EngineOptions`.

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.SourceResolver = ScriptSources.FileSystem("./scripts"));

var engine = new AuroraEngine(options);
```

## Fields

### `Default`

```csharp
static readonly EngineOptions Default
```

Default root configuration.

**Parameters**

None.

**Returns**

Returns `EngineOptions`.

```csharp
var options = EngineOptions.Default;
```

## Properties

### `Runtime`

```csharp
RuntimeOptions Runtime
```

Frozen runtime configuration.

**Parameters**

None.

**Returns**

Returns [RuntimeOptions](API-Host-RuntimeOptions).

```csharp
var hotReload = EngineOptions.Default.Runtime.EnableHotReload;
```

### `Compiler`

```csharp
CompilerOptions Compiler
```

Frozen compiler configuration.

**Parameters**

None.

**Returns**

Returns [CompilerOptions](API-Host-CompilerOptions).

```csharp
var mode = EngineOptions.Default.Compiler.Mode;
```

### `Optimization`

```csharp
OptimizationOptions Optimization
```

Frozen optimization configuration.

**Parameters**

None.

**Returns**

Returns [OptimizationOptions](API-Host-OptimizationOptions).

```csharp
var optimization = EngineOptions.Default.Optimization;
```

### `Output`

```csharp
OutputOptions Output
```

Frozen output configuration.

**Parameters**

None.

**Returns**

Returns [OutputOptions](API-Host-OutputOptions).

```csharp
var output = EngineOptions.Default.Output;
```

### `BuiltIns`

```csharp
IReadOnlyList<BuiltInModuleDefinition> BuiltIns
```

Immutable snapshot of native modules enabled for this engine. [EngineOptions.Default](#default) contains an empty list.

**Returns**

Returns a read-only list of [BuiltInModuleDefinition](API-Host-BuiltInModuleDefinition).

```csharp
var hasNativeCapabilities = EngineOptions.Default.BuiltIns.Count != 0; // false
```

## Methods

Each `With...` method returns a new `EngineOptions`; the original instance is unchanged.

### `WithCompiler`

```csharp
EngineOptions WithCompiler(Action<CompilerOptionsBuilder> configure)
```

Returns new options with compiler settings applied.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `configure` | `Action<CompilerOptionsBuilder>` | Yes | Callback receiving a [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder). |

**Returns**

Returns a new `EngineOptions`.

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.Mode = CompilationMode.Dynamic);
```

### `WithRuntime`

```csharp
EngineOptions WithRuntime(Action<RuntimeOptionsBuilder> configure)
```

Returns new options with runtime settings applied.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `configure` | `Action<RuntimeOptionsBuilder>` | Yes | Callback receiving a [RuntimeOptionsBuilder](API-Host-RuntimeOptionsBuilder). |

**Returns**

Returns a new `EngineOptions`.

```csharp
var options = EngineOptions.Default.WithRuntime(builder =>
    builder.HotReload = false);
```

### `WithOptimization`

```csharp
EngineOptions WithOptimization(Action<OptimizationOptionsBuilder> configure)
```

Returns new options with optimization settings applied.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `configure` | `Action<OptimizationOptionsBuilder>` | Yes | Callback receiving an [OptimizationOptionsBuilder](API-Host-OptimizationOptionsBuilder). |

**Returns**

Returns a new `EngineOptions`.

```csharp
var options = EngineOptions.Default.WithOptimization(builder =>
    builder.AutoModuleDirectCall = true);
```

### `WithOutput`

```csharp
EngineOptions WithOutput(Action<OutputOptionsBuilder> configure)
```

Returns new options with output settings applied.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `configure` | `Action<OutputOptionsBuilder>` | Yes | Callback receiving an [OutputOptionsBuilder](API-Host-OutputOptionsBuilder). |

**Returns**

Returns a new `EngineOptions`.

```csharp
var options = EngineOptions.Default.WithOutput(builder =>
    builder.AssemblyFile = "generated/AuroraScripts.dll");
```

### `WithBuiltIns`

```csharp
EngineOptions WithBuiltIns(Action<BuiltInModulesBuilder> configure)
```

Returns new options with the selected native modules. Existing selections are copied into the builder, so subsequent calls add to the previous immutable snapshot unless `Clear()` is used.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `configure` | `Action<BuiltInModulesBuilder>` | Yes | Callback receiving a [BuiltInModulesBuilder](API-Host-BuiltInModulesBuilder). |

**Returns**

Returns a new `EngineOptions`.

```csharp
using AuroraScript.Runtime.Package;

var options = EngineOptions.Default.WithBuiltIns(builtIns =>
{
    builtIns.Add(BuiltInModules.FileSystem);
    builtIns.Add(BuiltInModules.HttpClient);
});
```

Finalize the collection before constructing [AuroraEngine](API-Host-AuroraEngine). The engine uses the same snapshot for source resolution and runtime module registration.
