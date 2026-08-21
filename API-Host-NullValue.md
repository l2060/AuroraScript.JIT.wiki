# NullValue

Singleton script null object.

Namespace: `AuroraScript.Runtime.Types`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Singleton script null object.

## Quick Reference

A minimal use of `NullValue`.

```csharp
var missing = NullValue.Instance;

Console.WriteLine(ReferenceEquals(missing, NullValue.Instance)); // True
```

## Properties

### `Instance`

```csharp
static readonly NullValue Instance
```

**Parameters**

None.

**Returns**

Returns `NullValue`.

```csharp
var nullObject = NullValue.Instance;
```
