# Special Values

The built-in absence value and compiler-provided script context values.

[Script API Reference](API-Script-Reference)

## Overview

`null` is a language literal. `$state` and `$args` are not constructors or global objects; the compiler supplies them, so they are read directly rather than constructed or called.

> [!IMPORTANT]
> Neither name can be used as a `CompileBlock` parameter name.

## `null`

`null` is the built-in primitive value for an intentionally absent value. It is falsey, can be stored in arrays and objects, and can be compared directly. Reading a property or index from `null` raises a runtime error.

```aurorascript
var selected = null;
if (selected == null) selected = "default";
return selected; // "default"
```

## Context Values

### `$state`

**Returns**

The `ScriptObject` user state the host supplied when it created the `ScriptDomain`, or `null` when no state exists.

**Behavior**

Read-only from the script side. Treat the shape of the state object as a contract with the host.

**Example**

```javascript
@module(MAIN);

export func userName() {
    return $state.Name;
}
```

### `$args`

**Returns**

The collection of every argument the current function call received, readable through `length` and numeric indexes.

> [!TIP]
> Prefer explicit function parameters. Use `$args` only when variable arity is genuinely part of the function's contract.

**Example**

```javascript
@module(MAIN);

export func last() {
    return $args[$args.length - 1];
}
```
