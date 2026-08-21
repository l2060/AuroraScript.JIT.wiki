# ScriptType

Advanced abstract base for script-visible type constructor objects.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Advanced abstract base for script-visible type constructor objects.

Most host code should expose CLR types through AuroraEngine.RegisterType instead of subclassing ScriptType.

## Quick Reference

A minimal use of `ScriptType`.

```csharp
// Given a configured AuroraEngine named engine:
engine.RegisterType<DateTime>("HostDate", TypeAccess.Constructor);
```

## Properties

### `Name`

```csharp
string Name
```

**Parameters**

None.

**Returns**

Returns `string`.

## Methods

### `Construct`

```csharp
void Construct(ScriptContext ctx, Span<ScriptDatum> args, ref ScriptDatum result)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `ctx` | `ScriptContext` | Yes | Current script execution context. |
| `args` | `Span<ScriptDatum>` | Yes | Argument array passed to a script or callback. |
| `result` | `ScriptDatum` | Yes | Variable receiving the call result. |

**Returns**

None.
