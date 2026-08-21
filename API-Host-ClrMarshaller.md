# ClrMarshaller

Value conversion helper between CLR values and AuroraScript runtime values.

Namespace: `AuroraScript.Runtime.Interop`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ClrMarshaller` provides explicit boundary conversion. When an API already accepts [ScriptDatum](API-Host-ScriptDatum), pass the datum directly to avoid unnecessary object wrapping and conversion back.

> [!TIP]
> Use `ToDatum` and `ToScript` for ordinary host values; use `ScriptDatum` factories when exact runtime kinds are required.

## Quick Reference

A minimal use of `ClrMarshaller`.

```csharp
var arguments = ClrMarshaller.ToDatums(new object[] { 20, 22 });
var result = domain.Execute("MAIN", "add", arguments);
```

## Methods

### `ToDatum`

```csharp
static ScriptDatum ToDatum(object value)
```

Converts a CLR value to a runtime value.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `object` | Yes | CLR value to convert. |

**Returns**

Returns `ScriptDatum`.

```csharp
var datum = ClrMarshaller.ToDatum(new[] { 1, 2, 3 });
```

### `WriteToDatum`

```csharp
static void WriteToDatum(ref ScriptDatum datum, object value)
```

Writes a converted CLR value into an existing datum slot.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `datum` | `ref ScriptDatum` | Yes | Slot receiving the converted value. |
| `value` | `object` | Yes | CLR value to convert. |

**Returns**

None.

**Behavior**

Prefer this overload inside raw [ClrDatumDelegate](API-Host-ClrDatumDelegate) callbacks, where the result slot is already available by reference.

```csharp
var datum = ClrMarshaller.ToDatum(new[] { 1, 2, 3 });
ClrMarshaller.WriteToDatum(ref datum, "Aurora");
```

### `ToDatums`

```csharp
static ScriptDatum[] ToDatums(object[] values)
static ScriptDatum[] ToDatums(ScriptObject[] arguments)
```

Converts an argument array to runtime values.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `values` | `object[]` | Yes | CLR values to convert. Used by the first overload. |
| `arguments` | `ScriptObject[]` | Yes | Script objects to convert. Used by the second overload. |

**Returns**

Returns `ScriptDatum[]`.

```csharp
var arguments = ClrMarshaller.ToDatums(new object[] { 20, 22 });
var result = domain.Execute("MAIN", "add", arguments);
```

### `ToScript`

```csharp
static ScriptObject ToScript(object value)
```

Converts a CLR value to a script object.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `object` | Yes | CLR value to convert. |

**Returns**

Returns `ScriptObject` usable by scripts.

```csharp
var scriptValue = ClrMarshaller.ToScript(new { Name = "Aurora" });
```

### `TryConvertArgument`

```csharp
static bool TryConvertArgument(ScriptObject scriptValue, Type targetType, out object result)
static bool TryConvertArgument(in ScriptDatum datum, Type targetType, out object result)
```

Attempts to convert a script value to a requested CLR type.

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `scriptValue` | `ScriptObject` | Yes | Script object to convert. Used by the first overload. |
| `datum` | `in ScriptDatum` | Yes | Runtime value to convert. Used by the second overload. |
| `targetType` | `Type` | Yes | Requested CLR type. |
| `result` | `out object` | Yes | Receives the conversion result. |

**Returns**

`true` when conversion succeeded; otherwise `false`.

**Behavior**

The method reports failure through its return value instead of throwing, so the host decides how to handle an incompatible script value.

```csharp
var value = ScriptDatum.FromNumber(42);
if (ClrMarshaller.TryConvertArgument(value, typeof(int), out var result))
{
    Console.WriteLine((int)result);
}
```
