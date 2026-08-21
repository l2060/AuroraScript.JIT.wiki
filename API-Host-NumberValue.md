# NumberValue

Immutable script number wrapper.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Immutable script number wrapper.

## Quick Reference

A minimal use of `NumberValue`.

```csharp
var count = NumberValue.Of(42);

Console.WriteLine(count.Int32Value); // 42
```

## Constructors

### `NumberValue(double dValue = 0)`

Creates a `NumberValue` instance.

```csharp
NumberValue(double dValue = 0)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `dValue` | `double` | No | Initial numeric value. |

**Returns**

A new `NumberValue` instance.

## Properties

### `DoubleValue`

```csharp
double DoubleValue
```

**Parameters**

None.

**Returns**

Returns `double`.

### `Int32Value`

```csharp
int Int32Value
```

**Parameters**

None.

**Returns**

Returns `int`.

### `Int64Value`

```csharp
long Int64Value
```

**Parameters**

None.

**Returns**

Returns `long`.

## Methods

### `Of`

```csharp
static NumberValue Of(double value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `double` | Yes | Numeric value to wrap. |

**Returns**

Returns `NumberValue`.
