# ScriptModule

Runtime metadata for a compiled module

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ScriptModule` is the runtime object for one resolved script source. A named module can be obtained from `ScriptDomain.GetModule`; anonymous modules are reached through script imports or function metadata rather than host name lookup.

Runtime identity is `Source.FullPath`. `Name` is only the optional explicit lookup label used by host APIs and script `global.getModule`.

## Properties

### `Name`

```csharp
string Name
```

**Returns**

Module name declared by `@module`, or `null` for an anonymous module. The runtime never derives this value from a filename or path.

```csharp
// Given an initialized ScriptDomain named domain:
var module = (ScriptModule)domain.GetModule("MAIN");
Console.WriteLine(module.Name); // MAIN
```

### `Source`

Resolved source reference that identifies the module.

```csharp
ScriptSourceReference Source
```

**Returns**

The resolver root, resolver-relative path, and normalized absolute or virtual path. `Source.FullPath` identifies the module; `Source.ModulePath` is resolver-relative source information and is not a module name or registry key.

```csharp
// Given an initialized ScriptDomain named domain:
var module = (ScriptModule)domain.GetModule("MAIN");
Console.WriteLine(module.Source.ModulePath);
Console.WriteLine(module.Source.FullPath);
```
