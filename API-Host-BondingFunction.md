# BondingFunction

Script callable wrapper for a `ClrDatumDelegate`.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`BondingFunction` turns a raw [ClrDatumDelegate](API-Host-ClrDatumDelegate) into a value that scripts can call like any other function. It is the advanced path: the delegate receives the script context, the owning module, the argument span, and a `ref` result slot.

> [!TIP]
> For simple host functions, passing a normal CLR delegate to `ScriptGlobal.Define` is usually easier.

## Quick Reference

A minimal use of `BondingFunction`.

```csharp
ClrDatumDelegate answer = (
    ScriptContext ctx,
    ScriptObject module,
    Span<ScriptDatum> args,
    ref ScriptDatum result) =>
{
    result = ScriptDatum.FromNumber(42);
};

var function = new BondingFunction(answer);
```

## Constructors

### `BondingFunction`

```csharp
BondingFunction(ClrDatumDelegate callback)
```

Wraps a host delegate as a script-callable function.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `callback` | `ClrDatumDelegate` | Yes | Callback invoked by the runtime. |

**Returns**

A new `BondingFunction` instance.

```csharp
var function = new BondingFunction(answer);
```

## Properties

### `Name`

```csharp
string Name
```

Function name reported to scripts.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.WriteLine(function.Name);
```

## Fields

### `Target`

```csharp
ScriptObject Target
```

Object the function is bound to, or `null` when unbound.

**Parameters**

None.

**Returns**

Returns `ScriptObject`.

```csharp
var target = function.Target;
```

### `DatumMethod`

```csharp
ClrDatumDelegate DatumMethod
```

Underlying host delegate the function invokes.

**Parameters**

None.

**Returns**

Returns `ClrDatumDelegate`.

```csharp
var callback = function.DatumMethod;
```

## Methods

### `Bind`

```csharp
BondingFunction Bind(ScriptObject target)
```

Returns a function bound to the supplied target object.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `target` | `ScriptObject` | Yes | Object to bind as the call target. |

**Returns**

Returns `BondingFunction`.

```csharp
var bound = function.Bind(hostService);
```
