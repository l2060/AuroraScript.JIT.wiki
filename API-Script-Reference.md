# Script API Reference

Applies to **AuroraScript.JIT 4.0.0**.

[API Reference](API-Reference) · [Language Guide](Language-Guide)

Every entry below links to a dedicated page for a single object rather than to a section of a summary article. Each page documents the object's constructor, static members, and instance members with parameters, return values, boundary behavior, and a minimal AuroraScript example.

## On This Page

- [Core Values and Objects](#core-values-and-objects)
- [Typed Arrays](#typed-arrays)
- [Collections, Text, and Paths](#collections-text-and-paths)
- [Serialization and Typed Documents](#serialization-and-typed-documents)
- [Runtime and Utilities](#runtime-and-utilities)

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

Typed arrays are fixed-length, packed arrays whose element type is chosen at construction. They trade the flexibility of [Array](API-Array) for compact storage and predictable numeric behavior.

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
| [global](API-global) | Global execution object for the current `ScriptDomain`. |
| [$state and $args](API-Special-Values) | Compiler-provided context values rather than constructors. |

## Notes

- Type names, member names, and code identifiers are written exactly as the runtime exposes them, so examples can be copied without edits.
- AuroraScript is not an ECMAScript implementation: only the members documented here are guaranteed to exist, regardless of what a JavaScript engine would provide.
- Hosts can add or restrict globals; see [Host Integration](Host-Integration) for how the global object is populated.
