# Script API Reference

Applies to **AuroraScript.JIT 4.0.0**.

[API Reference](API-Reference) · [Language Guide](Language-Guide)

Every entry below links to a dedicated page for one object. Each page documents constructors, static members, instance members, parameters, return values, boundary behavior, and a minimal AuroraScript example. Read the [Language Guide](Language-Guide#literals-and-type-construction) first for literal spelling and type construction.

## On This Page

- [Core Values and Objects](#core-values-and-objects)
- [Typed Arrays](#typed-arrays)
- [Collections, Text, and Paths](#collections-text-and-paths)
- [Serialization and Typed Documents](#serialization-and-typed-documents)
- [Runtime and Utilities](#runtime-and-utilities)
- [Opt-In Native Modules](#opt-in-native-modules)

## Core Values and Objects

| Object | Purpose |
| --- | --- |
| [Object](API-Object) | Object creation, comparison, and copying. |
| [Array](API-Array) | Growable general-purpose array. |
| [String](API-String) | Text conversion and processing. |
| [Number](API-Number) | Numeric conversion, constants, and parsing. |
| [Boolean](API-Boolean) | Boolean conversion and constants. |
| [Date](API-Date) | Date and time value. |
| [Error](API-Error) | Script error value. |

## Typed Arrays

Typed arrays are fixed-length, packed arrays whose element type is chosen at construction. They trade the flexibility of [Array](API-Array) for compact storage and predictable numeric behavior. `typeof` returns the constructor name (`"Int8Array"`, `"UInt8Array"`, …), not `"object"` or `"array"`.

Signed integer elements:

| Object | Element type |
| --- | --- |
| [Int8Array](API-Int8Array) | Signed 8-bit integer. |
| [Int16Array](API-Int16Array) | Signed 16-bit integer. |
| [Int32Array](API-Int32Array) | Signed 32-bit integer. |
| [Int64Array](API-Int64Array) | Signed 64-bit integer. |

Unsigned integer elements:

| Object | Element type |
| --- | --- |
| [UInt8Array](API-UInt8Array) | Unsigned 8-bit integer. |
| [UInt16Array](API-UInt16Array) | Unsigned 16-bit integer. |
| [UInt32Array](API-UInt32Array) | Unsigned 32-bit integer. |
| [UInt64Array](API-UInt64Array) | Unsigned 64-bit integer. |

Other element types:

| Object | Element type |
| --- | --- |
| [Float64Array](API-Float64Array) | Double-precision floating-point number. |
| [BooleanArray](API-BooleanArray) | Boolean. |

The runtime currently provides `Float64Array` but not `Float32Array` or another `Float*` constructor. The script language has no separate `Unit` or `void` value; a function with a bare `return;` yields the normal absence value.

## Collections, Text, and Paths

| Object | Purpose |
| --- | --- |
| [HashMap](API-HashMap) | Key-value collection. |
| [StringBuffer](API-StringBuffer) | Incremental string construction. |
| [Regex](API-Regex) | Regular-expression value. |
| [Path](API-Path) | Protocol-aware path value. |

## Serialization and Typed Documents

| Object | Purpose |
| --- | --- |
| [JSON](API-JSON) | JSON parsing and serialization. |
| [TDoc](API-TDoc) | Typed document reading and writing; see the [TDoc format](Typed-Document) for the text syntax. |

## Runtime and Utilities

| Object | Purpose |
| --- | --- |
| [Math](API-Math) | Mathematical constants and functions. |
| [console](API-console) | Output and named timing. |
| [Proxy](API-Proxy) | Dynamic object-access interception. |
| [HotPatch](API-HotPatch) | Runtime module updates. |
| [global](API-global) | Global execution object with explicit-name module lookup and the path-keyed module registry. |
| [Special Values](API-Special-Values) | The `null` literal plus compiler-provided context values rather than constructors. |

## Opt-In Native Modules

These APIs are imported modules rather than global objects. The host must explicitly enable each capability through `EngineOptions.BuiltIns`; the default collection is empty.

| Module | Import | Purpose |
| --- | --- | --- |
| [fs](API-fs) | `import fs from "fs";` | Text, byte, path inspection, directory, copy, move, and delete operations. |
| [http](API-http) | `import http from "http";` | Buffered synchronous HTTP and asynchronous error-first callback requests. |

Relative imports such as `./fs` remain project modules even when the native `fs` module is enabled.

## Notes

- Type names, member names, and code identifiers must use the spelling exposed by the runtime; the examples are copy-ready.
- AuroraScript is not an ECMAScript implementation. Regardless of what another JavaScript engine provides, only the members listed here are guaranteed.
- Hosts may add or restrict global values; see [Host Integration](Host-Integration) for global injection.
- Native file-system and HTTP APIs are host-selected capabilities; an import alone cannot enable them at runtime.
