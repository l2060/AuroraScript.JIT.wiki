# ScriptDomain

Isolated script execution environment

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ScriptDomain` is bound to a compiled `AuroraEngine`, but owns an independent `Global`, module registry, and optional `UserState`. Runtime modules are registered by resolved source `FullPath`; the public name-based methods below expose only modules that explicitly declare `@module(NAME);`. It implements `IDisposable` and must be disposed when no longer needed.

## Properties

### `Global`

```csharp
ScriptGlobal Global
```

**Returns**

Current domain global, owning engine, and optional state.

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
Console.WriteLine(ReferenceEquals(domain.Engine, engine));
domain.Global.Define("REQUEST_ID", "r-42");
```

### `Engine`

```csharp
AuroraEngine Engine
```

**Parameters**

None.

**Returns**

Returns `AuroraEngine`.

### `UserState`

```csharp
ScriptObject UserState
```

**Parameters**

None.

**Returns**

Returns `ScriptObject`.

## Methods

### `Execute`

Executes an exported method in a module with an explicit `@module` name.

```csharp
ScriptDatum Execute(string moduleName, string methodName)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, params ScriptObject[] arguments)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, params ScriptDatum[] arguments)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, ScriptObject userState, params ScriptObject[] arguments)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, ScriptObject userState, params ScriptDatum[] arguments)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `moduleName` | `string` | Yes | Explicit `@module` name. No filename- or path-derived fallback is used. |
| `methodName` | `string` | Yes | Exported function name. |
| `arguments` | `ScriptObject[] / ScriptDatum[]` | Varies | Arguments passed to the exported method; the accepted element type depends on the selected overload. |
| `userState` | `ScriptObject` | Varies | Per-call host state used by overloads that explicitly accept it; overloads without it use the domain context. |

**Returns**

`ScriptDatum` result.

Anonymous modules cannot be executed through this API. They remain available to other scripts through path-based imports.

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
var executionResult = domain.Execute(
    "MAIN",
    "main",
    ScriptDatum.FromNumber(20));
```

### `GetMethod`

Gets a compiled closure for advanced host-side invocation.

```csharp
ClosureFunction GetMethod(string moduleName, string methodName)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `moduleName` | `string` | Yes | Explicit `@module` name. Anonymous modules are not searched. |
| `methodName` | `string` | Yes | Exported function name. |

**Returns**

`ClosureFunction` for advanced invocation, or `null` when the explicit module name or method is not found.

```csharp
// Given an initialized ScriptDomain named domain:
var method = domain.GetMethod("MAIN", "main");
var invocationResult = method.InvokeClrDetached(ScriptDatum.FromNumber(20));
```

prefer `Execute` normally; use `GetMethod` only when controlling `ScriptContext` or repeatedly invoking a closure is needed.

### `GetModule`

```csharp
ScriptObject GetModule(string moduleName)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `moduleName` | `string` | Yes | Explicit `@module` name. Anonymous modules are not searched. |

**Returns**

Module object, or `ScriptObject.Null` when no explicitly named module matches.

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
```

### `DynamicPatch`

Applies a hot patch to the domain.

```csharp
void DynamicPatch(ScriptSource source, HotPatchType patchType)
```

```csharp
void DynamicPatch(string modulePath, string script, HotPatchType patchType)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `source` | `ScriptSource` | Varies | Patch source supplied to the `ScriptSource` overload. |
| `patchType` | `HotPatchType` | Yes | `HotPatchType` flags. |
| `modulePath` | `string` | Varies | Exact absolute file path or virtual full path used by the string overload. |
| `script` | `string` | Varies | Patch source text. |

**Returns**

None.

```csharp
// Given an initialized ScriptDomain named domain:
domain.DynamicPatch(
    Path.GetFullPath("scripts/main.as"),
    "@module(MAIN); export func run() { return 42; }",
    HotPatchType.Replace);
```

#### Behavior and exceptions

> [!NOTE]
> The string overload requires an absolute file path or virtual full path under the current SourceResolver root. Composite resolvers choose the longest matching root. The resolved full path selects the target; `@module` name never does. An explicit patch name cannot rename a module already loaded at that path, while omitting `@module` preserves its existing explicit name. A new path creates a new named or anonymous module, subject to explicit-name conflict checks.

### `DynamicPatchAsync`

Asynchronously applies a hot patch to the domain.

```csharp
Task DynamicPatchAsync(ScriptSource source, HotPatchType patchType, CancellationToken cancellationToken = default)
```

```csharp
Task DynamicPatchAsync(string modulePath, string script, HotPatchType patchType, CancellationToken cancellationToken = default)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `source` | `ScriptSource` | Varies | Patch source supplied to the `ScriptSource` overload. |
| `patchType` | `HotPatchType` | Yes | Patch operation and dependency behavior. |
| `cancellationToken` | `CancellationToken` | No | Token used to cancel the asynchronous patch operation. |
| `modulePath` | `string` | Varies | Exact absolute file path or virtual full path used by the string overload. |
| `script` | `string` | Varies | Replacement or incremental script source used by the string overload. |

**Returns**

`Task` for patch completion.

```csharp
// Given an initialized ScriptDomain named domain:
await domain.DynamicPatchAsync(
    Path.GetFullPath("scripts/main.as"),
    "export func added() { return 1; }",
    HotPatchType.Incremental);
```

The `ScriptSource` overload likewise selects its target through `source.FullPath`, not through a declared name.

### `ReplacePatch`

Replaces the target module with in-memory patch source.

```csharp
void ReplacePatch(string modulePath, string script, bool ignoreDepends = false)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `modulePath` | `string` | Yes | Exact absolute file path or virtual full path of the loaded target. |
| `script` | `string` | Yes | Replacement or incremental source. |
| `ignoreDepends` | `bool` | No | Whether to skip dependency updates. |

**Returns**

None.

```csharp
// Given an initialized ScriptDomain named domain:
var mainPath = Path.GetFullPath("scripts/main.as");
domain.ReplacePatch(mainPath, "@module(MAIN); export func run() { return 42; }");
domain.IncrementalPatch(mainPath, "export func added() { return 1; }");
```

#### Behavior and exceptions

> [!NOTE]
> `modulePath` must be an absolute file path or virtual full path under the current SourceResolver root. It identifies the target independently of `@module`; an explicit patch name must match the loaded module, while an anonymous patch preserves the loaded name.

### `ReplacePatchAsync`

```csharp
Task ReplacePatchAsync(string modulePath, string script, bool ignoreDepends = false, CancellationToken cancellationToken = default)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `modulePath` | `string` | Yes | Absolute file path or virtual full path of the target module. |
| `script` | `string` | Yes | Replacement or incremental script source. |
| `ignoreDepends` | `bool` | No | `true` to skip dependent-module updates; otherwise `false`. |
| `cancellationToken` | `CancellationToken` | No | Token used to cancel the asynchronous patch operation. |

**Returns**

`Task`.

```csharp
// Given an initialized ScriptDomain named domain:
var mainPath = Path.GetFullPath("scripts/main.as");
await domain.ReplacePatchAsync(mainPath, "@module(MAIN); export func run() { return 42; }");
await domain.IncrementalPatchAsync(mainPath, "export func added() { return 1; }");
```

Both calls target `mainPath`. The second source is anonymous but retains the loaded module's `MAIN` name because the source identity is unchanged.

### `Dispose`

```csharp
void Dispose()
```

**Parameters**

None.

**Returns**

None.

Releases domain-associated resources; do not use the domain afterward.

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
var executionResult = domain.Execute("MAIN", "run");
```

### `IncrementalPatch`

Adds or updates members in the target module.

```csharp
void IncrementalPatch(string modulePath, string script, bool ignoreDepends = false)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `modulePath` | `string` | Yes | Absolute file path or virtual full path of the target module. |
| `script` | `string` | Yes | Replacement or incremental script source. |
| `ignoreDepends` | `bool` | No | `true` to skip dependent-module updates; otherwise `false`. |

**Returns**

None.

#### Behavior and exceptions

> [!NOTE]
> `modulePath` must be an absolute file path or virtual full path under the current SourceResolver root. It identifies the target independently of `@module`; an explicit patch name must match the loaded module, while an anonymous patch preserves the loaded name.

### `IncrementalPatchAsync`

```csharp
Task IncrementalPatchAsync(string modulePath, string script, bool ignoreDepends = false, CancellationToken cancellationToken = default)
```

**Parameters**

| Name | Type | Required | Description |
|---|---|---:|---|
| `modulePath` | `string` | Yes | Absolute file path or virtual full path of the target module. |
| `script` | `string` | Yes | Replacement or incremental script source. |
| `ignoreDepends` | `bool` | No | `true` to skip dependent-module updates; otherwise `false`. |
| `cancellationToken` | `CancellationToken` | No | Token used to cancel the asynchronous patch operation. |

**Returns**

Returns `Task`.

#### Behavior and exceptions

> [!NOTE]
> `modulePath` must be an absolute file path or virtual full path under the current SourceResolver root. It identifies the target independently of `@module`; an explicit patch name must match the loaded module, while an anonymous patch preserves the loaded name.
