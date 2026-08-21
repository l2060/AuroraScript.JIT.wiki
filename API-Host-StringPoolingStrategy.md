# StringPoolingStrategy

Controls how CLR strings are wrapped as runtime StringValue objects.

Namespace: `AuroraScript`. Kind: enum.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Controls how CLR strings are wrapped as runtime StringValue objects.

## Values

### `StringPoolingStrategy.None`

Always creates a new StringValue wrapper.

```csharp
var value = StringPoolingStrategy.None;
```

### `StringPoolingStrategy.Intern`

Uses the runtime string pool with weak references to reuse wrappers.

```csharp
var value = StringPoolingStrategy.Intern;
```
