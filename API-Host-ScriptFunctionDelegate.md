# ScriptFunctionDelegate

Low-level compiled function delegate shape used by advanced host callbacks.

Namespace: `AuroraScript.Runtime`. Kind: delegate.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Low-level compiled function delegate shape used by advanced host callbacks.

## Quick Reference

A minimal use of `ScriptFunctionDelegate`.

```csharp
ScriptFunctionDelegate countArguments = (ctx, args) =>
    ScriptDatum.FromNumber(args.Length);

```

## Methods

### `Invoke`

```csharp
ScriptDatum Invoke(ScriptContext ctx, Span<ScriptDatum> args)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `ctx` | `ScriptContext` | Yes | Current script execution context. |
| `args` | `Span<ScriptDatum>` | Yes | Argument array passed to a script or callback. |

**Returns**

Returns `ScriptDatum`.
