# BooleanValue

Immutable script boolean wrapper.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`BooleanValue` is the runtime object form of a script boolean. Because the type is immutable, the two canonical instances `True` and `False` are reused; `Of` returns one of them rather than allocating.

> [!TIP]
> When an API already accepts [ScriptDatum](API-Host-ScriptDatum), prefer `ScriptDatum.True`, `ScriptDatum.False`, or `ScriptDatum.FromBoolean` and avoid the object wrapper entirely.

## Quick Reference

A minimal use of `BooleanValue`.

```csharp
var enabled = BooleanValue.Of(true);

Console.WriteLine(enabled.Value); // True
```

## Fields

### `True`

```csharp
static readonly BooleanValue True
```

Canonical script `true` instance.

**Parameters**

None.

**Returns**

Returns `BooleanValue`.

```csharp
var current = BooleanValue.True;
```

### `False`

```csharp
static readonly BooleanValue False
```

Canonical script `false` instance.

**Parameters**

None.

**Returns**

Returns `BooleanValue`.

```csharp
var current = BooleanValue.False;
```

### `Value`

```csharp
bool Value
```

Underlying CLR boolean.

**Parameters**

None.

**Returns**

Returns `bool`.

```csharp
Console.WriteLine(enabled.Value); // True
```

### `IntValue`

```csharp
int IntValue
```

Numeric projection of the boolean.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
Console.WriteLine(enabled.IntValue);
```

### `StrValue`

```csharp
StringValue StrValue
```

String projection of the boolean.

**Parameters**

None.

**Returns**

Returns `StringValue`.

```csharp
Console.WriteLine(enabled.StrValue);
```

## Methods

### `Of`

```csharp
static BooleanValue Of(bool value)
```

Returns the canonical instance for a CLR boolean.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `bool` | Yes | Value to wrap. |

**Returns**

Returns `BooleanValue`.

**Behavior**

`Of` returns `True` or `False`, so results can be compared by reference.

```csharp
var enabled = BooleanValue.Of(true);
```
