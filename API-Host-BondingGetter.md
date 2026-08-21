# BondingGetter

Script object wrapper for a `ClrGetterDelegate`.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`BondingGetter` exposes a host-computed value as a script property. Each read calls the wrapped [ClrGetterDelegate](API-Host-ClrGetterDelegate), which writes into the `ref` result slot, so the value can be produced on demand instead of stored.

## Quick Reference

A minimal use of `BondingGetter`.

```csharp
ClrGetterDelegate answer = (
    ScriptObject target,
    ref ScriptDatum result) =>
{
    result = ScriptDatum.FromNumber(42);
};

var getter = new BondingGetter(answer);
```

## Constructors

### `BondingGetter`

```csharp
BondingGetter(ClrGetterDelegate callback)
```

Wraps a host getter delegate as a script-readable value.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `callback` | `ClrGetterDelegate` | Yes | Callback invoked by the runtime on each read. |

**Returns**

A new `BondingGetter` instance.

```csharp
var getter = new BondingGetter(answer);
```

## Fields

### `Name`

```csharp
string Name
```

Getter name reported to scripts.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
Console.WriteLine(getter.Name);
```

## Methods

### `Invoke`

```csharp
void Invoke(ScriptObject @object, ref ScriptDatum result)
```

Invokes the wrapped getter for the supplied object.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `object` | `ScriptObject` | Yes | Object the property is read from. |
| `result` | `ref ScriptDatum` | Yes | Slot receiving the read value. |

**Returns**

None.

**Behavior**

The runtime normally calls `Invoke` on property access; a host calls it directly only when reading the value outside script execution.

```csharp
var result = ScriptDatum.Null;
getter.Invoke(hostObject, ref result);
```
