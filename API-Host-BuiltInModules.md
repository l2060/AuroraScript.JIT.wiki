# BuiltInModules

Catalog of native modules shipped with AuroraScript.

Namespace: `AuroraScript.Runtime.Package`. Kind: static class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

Shipped native modules are explicit capabilities. `EngineOptions.Default` enables none of them. Select only the file-system or network access required by the application, then import the enabled bare path in script code.

```csharp
using AuroraScript.Runtime.Package;

var options = EngineOptions.Default.WithBuiltIns(builtIns =>
{
    builtIns.Add(BuiltInModules.FileSystem);
    builtIns.Add(BuiltInModules.HttpClient);
});
```

## Properties

### `FileSystem`

```csharp
static BuiltInModuleDefinition FileSystem
```

Enables the `fs` import and the APIs documented on [fs](API-fs).

```aurorascript
import fs from "fs";
```

### `HttpClient`

```csharp
static BuiltInModuleDefinition HttpClient
```

Enables the `http` import and its synchronous and callback APIs documented on [http](API-http).

```aurorascript
import http from "http";
```

## Resolution and Isolation

- Enabled bare paths resolve before the configured project source resolver.
- Relative imports such as `./fs` and `../http` continue to use project sources.
- Built-in module sources are dependencies and are not enumerated as project entries by parameterless `BuildAsync()`.
- Module objects are isolated between engines and script domains.
- Selecting a module on one `EngineOptions` instance does not enable it globally.

Both modules grant access outside the language runtime. Treat them as application capabilities, not harmless utility libraries; do not enable them for untrusted scripts without an appropriate process or operating-system sandbox.

