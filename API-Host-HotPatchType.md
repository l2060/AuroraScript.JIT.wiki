# HotPatchType

Flags controlling dynamic patch behavior.

Namespace: `AuroraScript.Core`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`HotPatchType` selects how a patch is applied by `ScriptDomain.DynamicPatch` and `ScriptDomain.DynamicPatchAsync`. The values are flags, so `IgnoreDepends` can be combined with a replace or incremental patch.

## Quick Reference

```csharp
domain.DynamicPatch(
    Path.GetFullPath("scripts/main.as"),
    "@module(MAIN); export func run() { return 42; }",
    HotPatchType.Replace);
```

The resolved full path selects the target module. `@module` names are checked for consistency but are not patch identifiers.

## Values

| Value | Description |
|---|---|
| `Replace` | Replaces all members of the target module with patch content. |
| `Incremental` | Adds new members and updates existing members with matching names. |
| `IgnoreDepends` | Ignores dependency updates when imported modules are already loaded. |

### `HotPatchType.Replace`

Replaces all members of the target module with patch content.

```csharp
var value = HotPatchType.Replace;
```

### `HotPatchType.Incremental`

Adds new members and updates existing members with matching names.

```csharp
var value = HotPatchType.Incremental;
```

### `HotPatchType.IgnoreDepends`

Ignores dependency updates when imported modules are already loaded.

```csharp
var value = HotPatchType.IgnoreDepends;
```
