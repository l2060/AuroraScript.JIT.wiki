# TypeAccess

Controls constructor and static-member access for registered CLR types.

Namespace: `AuroraScript.Runtime.Interop`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Controls constructor and static-member access for registered CLR types.

## Values

### `TypeAccess.Constructor`

Allows public instance constructors.

```csharp
var value = TypeAccess.Constructor;
```

### `TypeAccess.Static`

Allows public static properties, fields, and methods.

```csharp
var value = TypeAccess.Static;
```

### `TypeAccess.All`

Allows both constructors and static members.

```csharp
var value = TypeAccess.All;
```
