# AuroraScript Language Guide

Learn AuroraScript's core syntax, module model, runtime values, and host-global declarations.

Applies to **4.0.0**.

[Home](Home) · [Script API Reference](API-Script-Reference)

This is a complete authoring tutorial. AuroraScript is JavaScript-inspired, not an ECMAScript implementation; use this guide and the [Script API Reference](API-Script-Reference) instead of assuming browser or Node.js APIs.

## On This Page

- [Source File Basics](#source-file-basics)
- [Modules and Dependencies](#modules-and-dependencies)
- [Variables, Constants, and Scope](#variables-constants-and-scope)
- [Functions, Methods, and Closures](#functions-methods-and-closures)
- [Literals and Type Construction](#literals-and-type-construction)
- [Type Model and Strong Typing](#type-model-and-strong-typing)
- [Objects, Arrays, and Built-in Values](#objects-arrays-and-built-in-values)
- [Operators and Control Flow](#operators-and-control-flow)
- [Errors, Diagnostics, and Output](#errors-diagnostics-and-output)
- [Host Globals and Declaration Files](#host-globals-and-declaration-files)
- [Module or CompileBlock?](#module-or-compileblock)
- [Next steps](#next-steps)

## Source File Basics

AuroraScript source uses `//` line comments and `/* ... */` block comments. Identifiers may start with an ASCII letter, `_`, `$`, or a supported CJK character; digits are allowed after the first character. Whitespace and line breaks separate tokens, but declarations and expression statements should be terminated with `;`.

```aurorascript
// A comment can precede any declaration.
const greeting = "hello";
/* Block comments may span
   multiple lines. */
return greeting;
```

Use `var` and `const` for bindings; `let`, `class`, and JavaScript-only syntax are not part of the language. `@name` forms are compiler metadata or function annotations, not ordinary function calls.

## Modules and Dependencies

A module needs `@module(NAME);` only when host APIs or script `global.getModule` must retrieve it by name. `import` consumes module exports and `include` combines source; paths are resolved by the host's Source Resolver rather than by scripts reading the file system directly.

```aurorascript
// math.as
export func add(left, right) {
    return left + right;
}
```

```aurorascript
// main.as
@module(MAIN);
import math from "./math";

export func run() {
    return math.add(20, 22);
}
```

`@module(NAME);` should be the first effective statement (comments and blank lines may precede it). When the metadata is omitted, the module is anonymous. The compiler does not derive a default name from the filename or path. Anonymous modules are imported by path normally, but only explicitly named modules can be found through host `Execute`, `GetMethod`, or `GetModule` calls or script `global.getModule`.

The explicit name is a lookup label, not module identity. After Source Resolver resolution, the normalized absolute file path or virtual `ScriptSourceReference.FullPath` identifies the module for graph linking, initialization, imports, and runtime registration. Only explicit names participate in name-conflict checks, so two anonymous files such as `first/shared.as` and `second/shared.as` can coexist.

`global.getModule("NAME")` returns an already loaded module by its explicit name or `null` when no named module matches. It does not import a source. The underlying `global.modules` registry remains keyed only by resolved `FullPath`, so ordinary dependencies should continue to use `import`.

`import` binds one local alias to the exported module object. The alias is not the dependency's filename or `@module` name, and only exported declarations are visible. `include` is different: it combines another source file into the current module instead of creating a module object.

The current syntax does not provide named-import braces, default exports, or wildcard imports. Use the imported module object and its exported members explicitly.

Both forms must appear at the top of the module, before variables and functions. Paths are resolved by the host's Source Resolver; use `/` and omit `.as` unless a custom extension requires it:

```aurorascript
@module(REPORT);
include "./shared/format";
import math from "../math";

export func run(value) {
    return formatLabel(math.square(value));
}
```

Use `export` only at module scope. The supported exported declarations are `func`/`function`, `var`, `const`, and `enum`; helper declarations without `export` remain private to the module. `export declare` is invalid—host declarations belong in an `@global();` file.

Keep module initialization cheap. Top-level initializers run when the module is loaded, while exported functions run when called. Prefer a small exported API and private helpers over exporting every intermediate value.

## Variables, Constants, and Scope

Use `var` for mutable locals and `const` for bindings that are not reassigned. Functions can be passed as values and capture outer locals; cache repeatedly read properties in a local inside hot loops.

```aurorascript
func makeAdder(base) {
    return value => base + value;
}

var addTwenty = makeAdder(20);
return addTwenty(22); // 42
```

Declare one name per statement. `var` is reassignable; `const` prevents assignment after declaration and communicates that the binding is not meant to change:

```aurorascript
var total = 0;
const limit = 100;
var pending; // an uninitialized local starts as null

total = total + 1;
if (total < limit) pending = total;
```

Do not write JavaScript-style multi-declarations such as `var a = 1, b = 2;`; use separate statements. A `const` may hold a mutable object, but the binding itself cannot be replaced:

```aurorascript
const settings = { retries: 2 };
settings.retries = 3; // allowed: the object is mutable
// settings = {};     // compilation error: the const binding is fixed
```

The compiler rejects direct, compound, and increment assignments to constants (`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `++`, and `--`). Module-level constants can also be inlined when the host enables module-constant inlining, reducing repeated module reads.

Scopes include the module, function root, nested blocks, and `catch` blocks. Duplicate names in one scope are rejected. A child block may shadow an outer `var`; do not shadow a visible `const`, because the compiler rejects that declaration.

Destructuring binds several locals from one value:

```aurorascript
var { name, age } = { name: "Aurora", age: 6 };
var [first, second, ...rest] = [1, 2, 3, 4];
return [name, age, first, second, rest.join(",")];
```

Object destructuring names properties; array destructuring supports a final rest binding. Destructuring declarations require an initializer.

## Functions, Methods, and Closures

Declare a named function with either `func` or `function`. There are no return-type annotations; the returned value determines the runtime result.

```aurorascript
func clamp(value, minimum, maximum) {
    if (value < minimum) return minimum;
    if (value > maximum) return maximum;
    return value;
}

function label(value = "unknown") {
    return `value=${value}`;
}

return label(clamp(42, 0, 10)); // "value=10"
```

Parameters may have default expressions. A rest parameter begins with `...`, must be last, and collects the remaining arguments:

```aurorascript
func sum(first, ...rest) {
    var total = first;
    for (var value in rest) total += value;
    return total;
}

func describe(value) {
    return [$args.length, value];
}
```

Functions are values, so a function can be stored in a variable, passed to an API, or assigned to an object property. An object “method” is simply a function-valued property; define it explicitly rather than using a method shorthand:

```aurorascript
var operations = {
    add: (left, right) => left + right,
    format: value => `#${value}`,
};

return operations.format(operations.add(20, 22)); // "#42"
```

Use an arrow lambda for a short callback. A single parameter may omit parentheses; multiple parameters, defaults, or a block use parentheses:

```aurorascript
var increment = value => value + 1;
var add = (left, right = 0) => left + right;
var block = value => { return value * 2; };
```

Lambdas can capture variables from an outer scope. The captured binding remains alive and observes later assignments:

```aurorascript
func makeCounter(start) {
    var value = start;
    return () => { value++; return value; };
}

var next = makeCounter(10);
return [next(), next()]; // [11, 12]
```

## Literals and Type Construction

Use direct literals for the core value types. Other runtime types are created with their documented constructor or factory.

| Value | Script form | Details |
| --- | --- | --- |
| String | `'text'`, `"text"`, template string, or a block string starting with <code>|&gt; </code> | [String syntax](API-String#script-syntax) |
| Number | `42`, `3.14`, `6e2`, `0xFFF`, `100_00` | [Number syntax](API-Number#script-syntax) |
| Boolean | `true` or `false` | [Boolean syntax](API-Boolean#script-syntax) |
| Absence value | `null` | [Special Values](API-Special-Values#null) |
| General array | `[first, ...more]` | [Array literals](API-Array#array-literal-syntax) |
| Ordinary object | `{ name: "Aurora" }` | [Object literals](API-Object#object-literal-syntax) |
| Regex | `/pattern/flags` | [Regex literals](API-Regex#regex-literal-syntax) |

```aurorascript
var name = "Aurora";
var summary = `name=${name}, color=${0xFF}, count=${100_00}`;
var notes =
    |> one line
    |> another line
    ;
var record = { name, summary, values: [1, ...[2, 3]], enabled: true };
```

Strings may use single quotes (`'text'`) or double quotes (`"text"`) for ordinary immutable text. Backtick templates evaluate `${expression}` from left to right, while a block string starts each physical line with `|> `, preserves line breaks, and treats `${...}` as literal text. See [String syntax](API-String#script-syntax) for escapes and examples.

Numeric literals are decimal integers or fractions, exponent forms such as `6.02e23`, hexadecimal forms such as `0xFFF`, or decimal values with separators such as `100_00`. A separator must be between decimal digits; binary, octal, and BigInt literal forms are not supported. Script numbers are double precision, so integers outside the safe-integer range can lose precision. See [Number syntax](API-Number#script-syntax).

Use `new` for types that do not have a general script literal. Common examples are `new Date(value)`, `new Path(root, ...segments)`, `new HashMap(capacity)`, `new StringBuffer(initialValue)`, `new Error(message)`, and fixed-length packed arrays such as `new Int32Array(length)` or `new Float64Array(length)`. For a general array, `new Array(length)` creates `length` actual `null` slots; use `Array.withCapacity(length)` when you only want reserved storage. The [Script API Reference](API-Script-Reference) lists the available constructors; [TDoc](API-TDoc#native-tdoc-literals) also provides its own `tdoc` literal form for typed document values.

## Type Model and Strong Typing

AuroraScript is dynamically usable at the source level: a variable declaration does not contain an `int`, `string`, or `bool` annotation, and a value can cross a dynamic object or host boundary. Every value still has a runtime kind, and the compiler performs flow analysis to keep a stable kind native when it can prove that doing so preserves script semantics.

The core runtime kinds are:

| Kind | Typical values | Use |
| --- | --- | --- |
| `number` | `42`, `3.14`, `Number.NaN` | Double-precision script numbers. |
| `string` | `'text'`, `"text"`, templates | Immutable UTF-16 text. |
| `boolean` | `true`, `false` | Truth values. |
| `null` | `null` | An absent value. |
| `object` | `{ ... }`, `Date`, `Path`, `HashMap` | Objects with properties or type-specific members. |
| `array` | `[1, 2]` | Growable heterogeneous collection. |
| `function` | `func`, arrow lambdas | Callable values and closures. |
| `enum` | `enum Status { Ready, Failed = 4 }` | Read-only object whose members are numeric values. |
| object-like built-ins | `Error`, `Regex`, `Date`, `Path`, `HashMap`, `StringBuffer`, `Proxy` | Type-specific object values. |
| packed arrays | `Int8Array`, `UInt8Array`, `Int16Array`, `UInt16Array`, `Int32Array`, `UInt32Array`, `Int64Array`, `UInt64Array`, `Float64Array`, `BooleanArray` | Fixed-length homogeneous storage. |

There is no separate `Unit` or `void` value type. A bare `return;` produces the runtime absence value (`null`) rather than a distinct unit object. The current runtime exposes `Float64Array` for floating-point packed storage; `Float32Array` and other `Float*` constructors are not available.

Use `typeof` for a runtime type-name check. Primitive and privileged kinds stay lowercase; native objects that share object storage report their constructor name:

```aurorascript
return [
    typeof 1,                      // "number"
    typeof "text",                 // "string"
    typeof true,                   // "boolean"
    typeof null,                   // "null"
    typeof [],                     // "array"
    typeof {},                     // "object"
    typeof new Int8Array(2),       // "Int8Array"
    typeof new StringBuffer(""),   // "StringBuffer"
    typeof new HashMap(),          // "HashMap"
    typeof new Path("mem://app"),  // "Path"
];
```

`typeof` is not a static declaration and is not JavaScript `typeof` (a packed array is not `"object"`). Host code should call `ScriptDatum.TypeOf` / `GetTypeName` for the same strings; `ValueKind` is only the datum storage tag. Exact assertions such as `check Int8Array bytes` remain available for the typed backend. Helper APIs such as `Array.isArray(value)`, `Path.isPath(value)`, `Number.isInteger(value)`, and `Number.isNaN(value)` are still useful when you need a predicate rather than a name.

### Packed array constructors

Packed arrays are fixed-length and zero-initialized. Their element storage and common uses are:

| Constructor | Native storage | Typical use |
| --- | --- | --- |
| `Int8Array` | signed 8-bit integer | compact signed bytes and flags |
| `UInt8Array` | unsigned 8-bit integer | raw bytes and protocol buffers |
| `Int16Array` | signed 16-bit integer | samples and coordinate deltas |
| `UInt16Array` | unsigned 16-bit integer | character codes and small counters |
| `Int32Array` | signed 32-bit integer | indexes, counters, and bitwise kernels |
| `UInt32Array` | unsigned 32-bit integer | masks, hashes, and packed colors |
| `Int64Array` | signed 64-bit integer | ticks and wide offsets |
| `UInt64Array` | unsigned 64-bit integer | wide hashes and sequence numbers |
| `Float64Array` | 64-bit floating point | fractions, `NaN`, and infinities |
| `BooleanArray` | Boolean | visited sets and feature flags |

Construct one with `new TypeName(length)`, assign numeric indexes, and use `fill` when supported. Packed arrays do not provide `push`, `pop`, or element deletion. There is currently no `Float32Array`.

### What “strong typing” means here

The compiler's typed flow path is an optimization and correctness boundary, not a second source-language syntax. For example, a stable integer loop can remain a native CIL `int`, ordinary numeric arithmetic can remain a native `double`, and Boolean conditions can remain native `bool` until a dynamic value must be exposed:

```aurorascript
func sum(values) {
    var total = 0;
    var count = values.length;
    for (var i = 0; i < count; i++) {
        total += values[i];
    }
    return total;
}
```

When the compiler cannot prove a single kind—after a value is stored in a general object, read through a dynamic property, passed to an unknown host callback, or reassigned with an unrelated kind—it falls back to the normal `ScriptDatum` path. The fallback is intentional and preserves dynamic language behavior.

Packed arrays make the element type explicit:

```aurorascript
var distances = new Int32Array(nodeCount);
var scores = new Float64Array(nodeCount);
var visited = new BooleanArray(nodeCount);

for (var i = 0; i < nodeCount; i++) {
    distances[i] = i;
    scores[i] = i * 0.5;
    visited[i] = false;
}
```

They provide fixed length, contiguous primitive storage, predictable element conversion/range rules, and less per-element allocation than a general `Array`. Keep an exact packed-array value in a local or pass it directly to a specialized helper; placing it in an ordinary object erases the compile-time element type and uses the dynamic access path when it is read back.

`UInt8Array`, `Int16Array`, `Int32Array`, `Int64Array`, and the other packed arrays are eligible for the same fast path; the element width alone does not disable specialization. A dynamic container, unknown callback, or value that is widened to a generic `object`/`ScriptDatum` is what forces the fallback. Measure each workload because conversion and bounds checks can become the remaining cost after boxing has been removed.

For stable same-module helper calls, the compiler can infer a direct native call graph. `@directCall` is an optional hint when a helper must remain directly callable through conservative analysis:

```aurorascript
@directCall
func addOne(value) {
    return value + 1;
}
```

This is not a user-visible type annotation. It asks the compiler to specialize a proven call graph while retaining the ordinary dynamic fallback at unsupported boundaries. See [Performance and Benchmarks](Performance-and-Benchmarks) for the trade-offs.

### Why the native path matters

- A general `Array` stores dynamic `ScriptDatum` slots; stable native locals avoid repeated boxing and temporary wrapper values.
- Proven numeric operations, indexes, and same-module calls can use direct CIL instructions instead of generic property lookup and `ValueOps` dispatch.
- Packed arrays store elements at their actual width, improving memory usage and cache locality for large homogeneous data sets.

### Why use explicit types?

- Choose a packed array when memory layout, fixed length, or numeric throughput matters.
- Use `Int8Array`/`UInt8Array` for byte data, `Int32Array` for indexes and bitwise kernels, `Float64Array` for fractions and non-finite numbers, and `BooleanArray` for flags.
- Use `TDoc` explicit type names when a value must retain its identity across serialization. For example, `tdoc Int64Array [...]` preserves 64-bit storage that a plain numeric array cannot express exactly.
- Use registered CLR/CIL types only when the host has deliberately exposed them; a script type name does not load arbitrary .NET types.

Strong typing therefore adds predictable storage, safer boundaries, and a path to allocation-free native loops without requiring every script to give up dynamic values.

## Objects, Arrays, and Built-in Values

Ordinary objects suit flexible properties and `Array` suits heterogeneous collections. For known-length numeric loops, prefer `Int32Array`, `Float64Array`, `Int8Array`, or `BooleanArray`. Look up detailed members by object in the [Script API Reference](API-Script-Reference).

```aurorascript
var profile = { name: "Aurora", enabled: true };
var scores = [20, 22];
scores.push(42);
return profile.name + ":" + scores.join(",");
```

Use dot notation for identifier-like property names and brackets for dynamic or non-identifier keys:

```aurorascript
var key = "name";
profile.enabled = false;
profile[key] = "AuroraScript";
delete profile.enabled;
return key in profile && profile.name;
```

General arrays are growable and may contain mixed kinds. A bracket literal creates a general array; an omitted element is `null`, and `...value` spreads another collection:

```aurorascript
var values = [1, , 3];
var copy = [...values, 4];
return [values.length, values[1], copy.length]; // [3, null, 4]
```

Use a packed array when the length and element kind are known. All packed-array constructors are fixed length; they do not support `push` or `pop`. Use [Array](API-Array) for heterogeneous or growing data, [HashMap](API-HashMap) for keyed lookup with arbitrary keys, and [StringBuffer](API-StringBuffer) for repeated text appends.

## Operators and Control Flow

AuroraScript supports arithmetic, comparison, logical, bitwise, assignment, conditional, membership, and type operators:

| Category | Operators |
| --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` |
| Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| Logical | `&&`, `||`, `!` |
| Bitwise and shift | `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `++`, `--` |
| Other | `? :`, `in`, `typeof`, `delete` |

`&&` and `||` short-circuit, and all conditions use AuroraScript truthiness. The grammar provides `==` and `!=`; JavaScript's `===` and `!==` spellings are not supported.

Use the usual conditional and loop forms:

```aurorascript
if (ready) {
    start();
} else {
    wait();
}

while (queue.length > 0) {
    consume(queue.shift());
}

for (var i = 0; i < 10; i++) {
    console.log(i);
}

for (var key in profile) {
    console.log(key, profile[key]);
}
```

`for-in` follows the value's iterator: ordinary objects yield enumerable property names, arrays and packed arrays yield elements, strings yield characters, and `HashMap` yields keys. Cache a frequently read `length` in a local before a hot index loop.

`break` and `continue` apply only inside loops. `return` leaves the current function, and `throw` transfers control to a matching `catch`:

```aurorascript
func readFirst(values) {
    try {
        if (values.length == 0) throw new Error("empty input");
        return values[0];
    } catch (error) {
        console.error(error);
        return null;
    } finally {
        console.log("read complete");
    }
}
```

`delete target` removes an object property or a collection entry when that collection supports deletion. Packed-array elements cannot be deleted. `debugger` emits a breakpoint only in builds that include debug sequence points; it is otherwise safe to leave in diagnostic code.

## Errors, Diagnostics, and Output

Use `throw new Error(message)` for failures from which execution cannot continue; an expected “not found” result should usually return `null` or an agreed value. Use `console.log` and `console.error` for host-collected output.

```aurorascript
func findPositive(values) {
    var item = values.find(value => value > 0);
    if (item == null) throw new Error("positive value is required");
    console.log("found", item);
    return item;
}
```

Use `throw new Error(message)` when the caller cannot continue. Catch only errors that can be handled locally; otherwise let them reach the host with their script stack. For expected absence, return `null` or a documented result object instead of throwing.

`console.log` and `console.error` are host-collected diagnostics, not a replacement for a function's return value. Keep them out of performance-sensitive loops.

## Host Globals and Declaration Files

Names injected by the host through `ScriptGlobal` can be used directly in scripts. For editor diagnostics and completion, add a standalone `@global();` declaration file visible to the Resolver; use `declare const`, `declare var`, or `declare func`, not `export declare`.

```aurorascript
@global();

declare const APP_NAME;
declare func HOST_ADD(left, right);
```

The declaration file is compile-time metadata only; it does not create or initialize the host value. The host must still define the names on the script domain:

```csharp
using var domain = engine.CreateDomain(global =>
{
    global.Define("APP_NAME", "Aurora");
    global.Define("HOST_ADD", (Func<int, int, int>)((left, right) => left + right));
});
```

Rules for a global declaration file:

- `@global();` must be the first effective statement.
- It cannot also contain `@module`, `import`, `include`, or `export`.
- `declare var/const` accepts one simple name with no initializer or destructuring.
- `declare func` describes a host callback and ends with `;`.
- Do not put `declare` inside an ordinary module.

Scripts read the compiler-provided [$state and $args](API-Special-Values) values directly. `$state` is the host-supplied user state, and `$args` contains the arguments received by the current function.

## Module or CompileBlock?

Use a full module when the source has `@module`, imports/includes, module-level declarations, exported functions, or code that the host will build once and call repeatedly:

```aurorascript
@module(MAIN);

export func run(left, right) {
    return left + right;
}
```

Use `CompileBlock` when the host wants only a function body with a known parameter list:

```aurorascript
var total = 0;
var count = values.length;
for (var i = 0; i < count; i++) {
    total += values[i];
}
return total;
```

A compile block does not support `@module`, `@global();`, `import`, `include`, `export`, or `declare`. The host supplies names such as `values` as parameters, and the block should normally end with `return`.

## Next steps

- Use [String](API-String), [Number](API-Number), [Array](API-Array), [Object](API-Object), and [Regex](API-Regex) for the complete syntax and member reference for each literal type.
- [Host Integration](Host-Integration): configure resolvers, domains, state, and CLR interop.
- [Cookbook](Cookbook): complete small examples for common tasks.
- [Performance and Benchmarks](Performance-and-Benchmarks): hot-path patterns and reproducible measurement.
- [TDoc Typed Document](Typed-Document): a data format that preserves dates, packed arrays, paths, and registered CLR/CIL types.
