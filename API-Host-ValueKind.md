# ValueKind

Storage and hot-path dispatch tags for ScriptDatum.

Namespace: `AuroraScript.Runtime`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ValueKind` identifies how a [ScriptDatum](API-Host-ScriptDatum) is stored. It is **not** the script type-name registry.

Packed arrays (`Int8Array`, `UInt8Array`, …), `StringBuffer`, `Path`, and `HashMap` remain `ValueKind.Object`. Use `ScriptDatum.TypeOf` or `GetTypeName` (the same names as the script `typeof` operator) for identity. Do not add enum members for new native types; remaining flag bits are reserved for privileged storage shapes.

## Values

### `ValueKind.Null`

Null value.

```csharp
var value = ValueKind.Null;
```

### `ValueKind.Boolean`

Boolean value.

```csharp
var value = ValueKind.Boolean;
```

### `ValueKind.Number`

Double-precision number.

```csharp
var value = ValueKind.Number;
```

### `ValueKind.String`

String value.

```csharp
var value = ValueKind.String;
```

### `ValueKind.Object`

Base object-backed value, including packed arrays, `StringBuffer`, `Path`, `HashMap`, and plain objects.

```csharp
var value = ValueKind.Object;
```

### `ValueKind.Array`

Script array object.

```csharp
var value = ValueKind.Array;
```

### `ValueKind.Date`

Date object.

```csharp
var value = ValueKind.Date;
```

### `ValueKind.Regex`

Regular-expression object.

```csharp
var value = ValueKind.Regex;
```

### `ValueKind.Function`

Script closure function.

```csharp
var value = ValueKind.Function;
```

### `ValueKind.Type`

CLR type wrapper visible to scripts.

```csharp
var value = ValueKind.Type;
```

### `ValueKind.ClrFunction`

CLR method wrapper function.

```csharp
var value = ValueKind.ClrFunction;
```

### `ValueKind.ClrBonding`

CLR bonding function.

```csharp
var value = ValueKind.ClrBonding;
```

### `ValueKind.Error`

Script error object.

```csharp
var value = ValueKind.Error;
```
