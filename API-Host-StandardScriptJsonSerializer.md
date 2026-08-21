# StandardScriptJsonSerializer

Default JSON serializer matching JSON.stringify-style behavior for functions and circular references.

Namespace: `AuroraScript.Runtime.Serialization`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Default JSON serializer matching JSON.stringify-style behavior for functions and circular references.

## Quick Reference

This type has no additional listed public members; use it through its base-type API or a host configuration point.

```csharp
ScriptJsonSerializer serializer = new StandardScriptJsonSerializer();
var json = serializer.Serialize(ScriptDatum.FromNumber(42));
```
