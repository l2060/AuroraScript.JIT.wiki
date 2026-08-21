# ObjectFlags

Flags controlling ScriptObject mutability.

Namespace: `AuroraScript.Runtime.Types`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Flags controlling ScriptObject mutability.

## Values

### `ObjectFlags.None`

Sets no flags.

```csharp
var value = ObjectFlags.None;
```

### `ObjectFlags.Frozen`

The object is frozen and can no longer be modified.

```csharp
var value = ObjectFlags.Frozen;
```

### `ObjectFlags.Immutable`

The object is immutable, typically for built-in constants.

```csharp
var value = ObjectFlags.Immutable;
```
