# ScriptMethodDelegate

Delegate shape for host-held callable script methods.

Namespace: `AuroraScript.Runtime`. Kind: delegate.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Delegate shape for host-held callable script methods.

## Quick Reference

A minimal use of `ScriptMethodDelegate`.

```csharp
ScriptMethodDelegate echo = (userState, arguments) =>
    arguments.Length == 0 ? ScriptDatum.Null : arguments[0];

var echoed = echo(null, ScriptDatum.FromNumber(42));
Console.WriteLine(echoed.Number); // 42
```

## Methods

### `Invoke`

```csharp
ScriptDatum Invoke(ScriptObject userState = null, params ScriptDatum[] arguments)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `userState` | `ScriptObject` | No | User state associated with the execution context. |
| `arguments` | `ScriptDatum[]` | No | Argument array passed to a script or callback. |

**Returns**

Returns `ScriptDatum`.
