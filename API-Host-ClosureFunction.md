# ClosureFunction

Compiled script function object returned by `GetMethod` and function-valued properties.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ClosureFunction` is a handle to a compiled script function together with its captured environment. Hosts obtain one from [ScriptDomain](API-Host-ScriptDomain).`GetMethod` or by reading a function-valued property, then invoke it directly.

> [!TIP]
> Prefer `ScriptDomain.Execute` for ordinary calls. Use `ClosureFunction` when the host needs to control the `ScriptContext` or invoke the same closure repeatedly, for example from a callback stored by the host.

## Quick Reference

A minimal use of `ClosureFunction`.

```csharp
var run = domain.GetMethod("MAIN", "run");
if (run is not null)
{
    var result = run.InvokeClrDetached(ScriptDatum.FromNumber(20));
    Console.WriteLine(result);
}
```

## Fields

### `FuncName`

```csharp
string FuncName
```

Script function name.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.WriteLine(run.FuncName);
```

### `Module`

```csharp
ScriptModule Module
```

Module the function was compiled in.

**Parameters**

None.

**Returns**

Returns `ScriptModule`.

```csharp
var module = run.Module;
```

## Methods

### `InvokeClr`

```csharp
ScriptDatum InvokeClr(ScriptContext ctx, params ScriptDatum[] args)
```

Invokes the closure using an active script context.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `ctx` | `ScriptContext` | Yes | Active script execution context. |
| `args` | `ScriptDatum[]` | No | Positional arguments passed to the function. |

**Returns**

Returns `ScriptDatum`.

**Behavior**

Use this overload while already inside script execution, such as from a host callback that received a `ScriptContext`.

```csharp
ClrDatumDelegate invoke = (
    ScriptContext ctx,
    ScriptObject module,
    Span<ScriptDatum> args,
    ref ScriptDatum result) =>
{
    result = run.InvokeClr(ctx, ScriptDatum.FromNumber(20));
};
```

### `InvokeClrDetached`

```csharp
ScriptDatum InvokeClrDetached(params ScriptDatum[] args)
ScriptDatum InvokeClrDetached(ScriptObject userState, params ScriptDatum[] args)
```

Invokes the closure from a new root context; use for deferred or asynchronous host calls.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `userState` | `ScriptObject` | Yes | Host state attached to the new root context. Used by the second overload. |
| `args` | `ScriptDatum[]` | No | Positional arguments passed to the function. |

**Returns**

Returns `ScriptDatum`.

**Behavior**

The call creates its own root context, so it is safe after the originating `Execute` call has returned.

```csharp
var result = run.InvokeClrDetached(ScriptDatum.FromNumber(20));
```
