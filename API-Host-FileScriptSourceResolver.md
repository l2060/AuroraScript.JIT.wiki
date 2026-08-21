# FileScriptSourceResolver

Backward-compatible alias for the default file-system resolver.

Namespace: `AuroraScript.Source`. Kind: class.

[Back to .NET Host API Reference](API-Host-Reference)

## Overview

`FileScriptSourceResolver` exists so existing host code keeps compiling. It exposes a single shared `Instance` over the default file-system behavior described in [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver).

> [!TIP]
> Prefer `ScriptSources.FileSystem(root)` or [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver) for new host code, because both let the host choose the root explicitly.

## Quick Reference

A minimal use of `FileScriptSourceResolver`.

```csharp
// Kept for existing code; new code should use ScriptSources.FileSystem.
var resolver = FileScriptSourceResolver.Instance;
```

## Fields

### `Instance`

```csharp
static readonly FileScriptSourceResolver Instance
```

Shared resolver instance.

**Parameters**

None.

**Returns**

Returns `FileScriptSourceResolver`.

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.SourceResolver = FileScriptSourceResolver.Instance);
```
