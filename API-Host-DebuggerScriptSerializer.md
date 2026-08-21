# DebuggerScriptSerializer

JSON serializer variant intended for debugger inspection.

Namespace: `AuroraScript.Runtime.Serialization`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`DebuggerScriptSerializer` is a [ScriptJsonSerializer](API-Host-ScriptJsonSerializer) implementation shaped for inspection rather than data exchange. Use it through the base-type API, or install it as the runtime serializer through `EngineOptions.WithRuntime`.

> [!NOTE]
> The schema records no additional public members for this type; its surface is the inherited `ScriptJsonSerializer` API.

## Quick Reference

A minimal use of `DebuggerScriptSerializer`.

```csharp
ScriptJsonSerializer serializer = new DebuggerScriptSerializer();
var json = serializer.Serialize(ScriptDatum.FromNumber(42));
```

## Related APIs

- [ScriptJsonSerializer](API-Host-ScriptJsonSerializer)
- [StandardScriptJsonSerializer](API-Host-StandardScriptJsonSerializer)
