# OutputOptions

Persistence-output settings

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`OutputOptions` is used when a persistable assembly or output-level settings are required. Configure it through `EngineOptions.WithOutput`; `Persistence` requires `net9.0` or later.

## Properties

### `Default`

```csharp
static readonly OutputOptions Default
```

**Returns**

Default output settings.

```csharp
var output = OutputOptions.Default;
```

### `AssemblyFile`

Target path for the generated script assembly when using Persistence mode.

```csharp
string AssemblyFile
```

Target path for the generated assembly in `Persistence` mode.

**Returns**

Returns `string`.

```csharp
var options = EngineOptions.Default.WithOutput(builder =>
    builder.AssemblyFile = "generated/AuroraScripts.dll");
```

### `EnableConfused`

```csharp
bool EnableConfused
```

Controls the output-confusion-related switch.

**Returns**

Returns `bool`.

```csharp
var options = EngineOptions.Default.WithOutput(builder =>
    builder.Confused = false);
```
