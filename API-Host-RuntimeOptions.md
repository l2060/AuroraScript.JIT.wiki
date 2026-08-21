# RuntimeOptions

Runtime settings used while scripts execute

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`RuntimeOptions` is the immutable `EngineOptions.Runtime` snapshot. Configure it through `EngineOptions.WithRuntime` and `RuntimeOptionsBuilder`.

## Properties

### `Default`

```csharp
static readonly RuntimeOptions Default
```

**Parameters**

None.

**Returns**

Returns `RuntimeOptions`.

**Example**

```csharp
var value = RuntimeOptions.Default;
```

### `EnableHotReload`

```csharp
bool EnableHotReload
```

**Parameters**

None.

**Returns**

Returns `bool`.

### `JsonSerializer`

```csharp
ScriptJsonSerializer JsonSerializer
```

**Parameters**

None.

**Returns**

Returns `ScriptJsonSerializer`.

### `DateTimeFormat`

```csharp
string DateTimeFormat
```

**Parameters**

None.

**Returns**

Returns `string`.

### `ConsoleStdOut`

```csharp
TextWriter ConsoleStdOut
```

**Parameters**

None.

**Returns**

Returns `TextWriter`.

### `ConsoleErrorOut`

```csharp
TextWriter ConsoleErrorOut
```

**Parameters**

None.

**Returns**

Returns `TextWriter`.

### `StringPooling`

```csharp
StringPoolingStrategy StringPooling
```

**Parameters**

None.

**Returns**

Returns `StringPoolingStrategy`.
