# ScriptModule

Runtime metadata for a compiled module

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ScriptModule` is the module object, usually obtained from `ScriptDomain.GetModule` or function metadata. It is primarily for diagnostics, path handling, and advanced host integration.

## Properties

### `Name`

```csharp
string Name
```

**Returns**

Module name declared by `@module`.

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
Console.WriteLine(module.Name); // MAIN
```

### `ModulePath`

Resolver-relative module path.

```csharp
string ModulePath
```

**Returns**

Resolver-relative module path.

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
Console.WriteLine(module.ModulePath);
```

### `FullPath`

Normalized absolute file path or virtual full path of the module source.

```csharp
string FullPath
```

**Returns**

Absolute or virtual full path of the source.

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
Console.WriteLine(module.FullPath);
```
