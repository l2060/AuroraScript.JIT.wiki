# ScriptGlobal

Global object for one domain

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ScriptGlobal` is the main entry point for exposing values, delegates, and objects to scripts. `Define` sets writability and enumerability; `SetPropertyValue` updates existing or dynamic global members.

Every runtime global also exposes the intrinsic script method `global.getModule(moduleName)`, documented in [the script global API](API-global). It searches already loaded modules by explicit `@module` name without adding name keys to the path-keyed registry. This intrinsic does not add a public CLR method to `ScriptGlobal`; host code should continue to use `ScriptDomain.GetModule`.

## Properties

### `Engine`

```csharp
AuroraEngine Engine
```

**Returns**

Owning `AuroraEngine`.

```csharp
// Given a configured AuroraEngine named engine:
var global = engine.NewEnvironment();
Console.WriteLine(ReferenceEquals(global.Engine, engine));
```

## Methods

### `Define`

Defines a host value, ScriptDatum, ScriptObject, or delegate on the global object.

```csharp
void Define(string key, object value, bool writeable = true, bool enumerable = true)
```

```csharp
void Define(string key, ScriptDatum value, bool writeable = true, bool enumerable = true)
```

```csharp
void Define(string key, ScriptObject value, bool writeable = true, bool enumerable = true)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `key` | `string` | Yes | Script name. |
| `value` | `object / ScriptDatum / ScriptObject` | Yes | CLR object, `ScriptObject`, or `ScriptDatum`. |
| `writeable` | `bool` | No | Whether scripts may write it. |
| `enumerable` | `bool` | No | Whether it participates in enumeration. |

**Returns**

None.

```csharp
// Given a configured AuroraEngine named engine:
var global = engine.NewEnvironment();
global.Define("HOST_ADD", (Func<int, int, int>)((left, right) => left + right));
global.Define("BUILD", ScriptDatum.FromNumber(4), writeable: false, enumerable: true);
```

### `SetPropertyValue`

```csharp
void SetPropertyValue(string key, object value)
```

```csharp
void SetPropertyValue(string key, ScriptObject value)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `key` | `string` | Yes | Global name to update. |
| `value` | `object / ScriptObject` | Yes | CLR object or `ScriptObject`. |

**Returns**

None.

```csharp
// Given a configured AuroraEngine named engine:
var global = engine.NewEnvironment();
global.SetPropertyValue("REQUEST_ID", "r-42");
```

when scripts need static diagnostics and completion, create a `@global();` declaration file rather than redefining host globals in script.
