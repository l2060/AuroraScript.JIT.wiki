# global

Compiler-provided global execution object for the current script domain.

[Script API Reference](API-Script-Reference)

## Overview

`global` is the global object the compiler provides for the current script domain. Host-injected variables and functions can be read through it, and it exposes explicit-name module lookup plus the loaded-module registry.

A script can normally read an unshadowed host global by name directly. Reach for `global` when explicit object access is useful, for example when a local variable shadows the name you need.

## Methods

### `global.getModule`

Returns an already loaded module by its explicit `@module` name.

```aurorascript
global.getModule(moduleName: string): object|null
```

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `moduleName` | `string` | Yes | Exact name declared by `@module(NAME);`. |

Returns the matching module object, or `null` when the name is missing, anonymous, or not loaded in the current script domain. The call does not import or compile a source and never derives a name from a filename or path.

Enabled built-in modules are already loaded and can be returned by their explicit names. A disabled built-in remains unavailable; `global.getModule` does not grant or enable host capabilities.

```aurorascript
@module(MAIN);

export func timerModule() {
    return global.getModule("TIMER_LIB");
}
```

Use ordinary `import` for static dependencies. `global.getModule` is intended for dynamic explicit-name lookup.

## Properties

### `global.modules`

**Returns**

`object` — the registry of modules loaded in the current script domain.

> [!NOTE]
> Current entries are keyed by normalized absolute or virtual source `FullPath`, including anonymous modules. Explicit `@module` names and resolver-relative `ModulePath` values are not additional registry keys. `global.getModule(name)` performs explicit-name lookup without changing these keys. The registry is intended for diagnostics and advanced integration, so do not build application logic on its internal shape.

**Example**

```javascript
@module(MAIN);

export func moduleRegistry() {
    return global.modules;
}
```
