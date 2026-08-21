# CompilerOptions

Compiler input and compilation mode settings.

Namespace: `AuroraScript`. Kind: record.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`CompilerOptions` controls where scripts are read from, which compilation mode is used, and module compilation parallelism. The record is immutable; set it through `EngineOptions.WithCompiler`, which hands a [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder) to the callback.

## Quick Reference

A minimal use of `CompilerOptions`.

```csharp
var options = EngineOptions.Default.WithCompiler(builder => builder
    .WithMode(CompilationMode.Dynamic)
    .WithExtName(".as")
    .WithMaxDegreeOfParallelism(4)
    .WithSourceResolver(ScriptSources.FileSystem("scripts")));
```

## Fields

### `Default`

```csharp
static readonly CompilerOptions Default
```

Default compiler configuration.

**Parameters**

None.

**Returns**

Returns `CompilerOptions`.

```csharp
var options = CompilerOptions.Default;
```

## Properties

### `Mode`

```csharp
CompilationMode Mode
```

Emit strategy for compiled scripts.

**Parameters**

None.

**Returns**

Returns [CompilationMode](API-Host-CompilationMode).

```csharp
var mode = EngineOptions.Default.Compiler.Mode;
```

### `ExtName`

```csharp
string ExtName
```

Script extension enumerated by the resolver.

**Parameters**

None.

**Returns**

Returns `string`.

```csharp
var extension = EngineOptions.Default.Compiler.ExtName;
```

### `MaxDegreeOfParallelism`

```csharp
int MaxDegreeOfParallelism
```

Module compilation parallelism.

**Parameters**

None.

**Returns**

Returns `int`.

```csharp
var parallelism = EngineOptions.Default.Compiler.MaxDegreeOfParallelism;
```

### `SourceResolver`

```csharp
IScriptSourceResolver SourceResolver
```

Resolver used to locate and load entry, import, and include sources.

**Parameters**

None.

**Returns**

Returns [IScriptSourceResolver](API-Host-IScriptSourceResolver).

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.SourceResolver = ScriptSources.FileSystem("scripts"));
```
