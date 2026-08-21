# ScriptError

Script-level error object exposed through runtime exceptions and script values.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Script-level error object exposed through runtime exceptions and script values.

## Quick Reference

A minimal use of `ScriptError`.

```javascript
@module(MAIN);

export func run() {
    throw new Error("invalid input");
}
```

## Properties

### `Message`

```csharp
string Message
```

**Parameters**

None.

**Returns**

Returns `string`.

### `StackTrace`

```csharp
AuroraStackTrace[] StackTrace
```

**Parameters**

None.

**Returns**

Returns `AuroraStackTrace[]`.
