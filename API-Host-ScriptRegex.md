# ScriptRegex

Script regular expression wrapper over System.Text.RegularExpressions.Regex.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Script regular expression wrapper over System.Text.RegularExpressions.Regex.

## Quick Reference

A minimal use of `ScriptRegex`.

```csharp
var regex = new ScriptRegex(
    new Regex("^\\d+$"),
    "");

var matched = regex.Test(ScriptDatum.FromString("42"));
Console.WriteLine(matched); // True
```

## Constructors

### `ScriptRegex(Regex regex, string flags)`

Creates a `ScriptRegex` instance.

```csharp
ScriptRegex(Regex regex, string flags)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `regex` | `Regex` | Yes | CLR regular expression to wrap. |
| `flags` | `string` | Yes | Regular-expression flags. |

**Returns**

A new `ScriptRegex` instance.

## Methods

### `Test`

```csharp
bool Test(ScriptDatum value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `value` | `ScriptDatum` | Yes | Script value converted to text and tested against the regular expression. |

**Returns**

Returns `bool`.

### `Match`

```csharp
ScriptObject Match(StringValue str)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `str` | `StringValue` | Yes | The `StringValue` parameter required by the signature. |

**Returns**

Returns `ScriptObject`.

### `MatchOfGlobal`

```csharp
ScriptObject MatchOfGlobal(StringValue str)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `str` | `StringValue` | Yes | The `StringValue` parameter required by the signature. |

**Returns**

Returns `ScriptObject`.

### `MatchAll`

```csharp
ScriptArray MatchAll(StringValue str)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `str` | `StringValue` | Yes | The `StringValue` parameter required by the signature. |

**Returns**

Returns `ScriptArray`.

### `HasFlag`

```csharp
bool HasFlag(string flag)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `flag` | `string` | Yes | Flag to inspect or apply. |

**Returns**

Returns `bool`.
