# ScriptSource and References

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`ScriptSource` represents source text and path identity; `MemorySource` is a string-backed implementation; `ScriptSourceReference` is the resolved reference produced by Source Resolver lookup. Resolvers usually create these types, while application code usually uses `ScriptSources`.

`FullPath` is the compiled and runtime module identity. `SourcePath` is resolver-relative source information; neither `SourcePath` nor the filename creates an `@module` name.

## Properties

### `BaseDirectory`

Resolver root used for module-relative paths and source read routing.

```csharp
string BaseDirectory
```

**Returns**

Resolver root, module-relative path, full or virtual path, and source text.

```csharp
ScriptSource source = new MemorySource("mem://app/", "mem://app/main.as", "@module(MAIN);");
Console.WriteLine(source.FullPath);
Console.WriteLine(source.Code);
```

### `SourcePath`

Source path relative to the resolver root. It is not a module name or module identity.

```csharp
string SourcePath
```

**Parameters**

None.

**Returns**

Returns `string`.

### `FullPath`

Absolute file path or virtual source identifier.

```csharp
string FullPath
```

**Parameters**

None.

**Returns**

Returns `string`.

### `Code`

```csharp
string Code
```

**Parameters**

None.

**Returns**

Returns `string`.

## Methods

### `ReadSource`

```csharp
string ReadSource()
```

**Parameters**

None.

**Returns**

Source text.

```csharp
var source = new MemorySource("mem://app/", "mem://app/main.as", "@module(MAIN);");
var text = source.ReadSource();
```
