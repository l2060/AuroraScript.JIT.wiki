# CompilationMode

控制生成代码的发出和加载方式。

命名空间：`AuroraScript`。类型：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompilationMode` 选择已编译脚本的发出策略。通过 `EngineOptions.WithCompiler` 设置，可使用 `builder.Mode` 或 `builder.WithMode(...)`。

## 快速参考

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.Mode = CompilationMode.Dynamic);
```

## 值

| 值 | 说明 |
|---|---|
| `Persistence` | 将已编译程序集输出持久化到文件或流，并可保存 DLL/PDB。 |
| `OnlyRun` | 仅在内存中编译并运行，不提供标准 PDB 调试。 |
| `Dynamic` | 编译为动态方法，用于常规高性能执行。 |

### `CompilationMode.Persistence`

将已编译程序集输出持久化到文件或流，并可保存 DLL/PDB。

```csharp
var value = CompilationMode.Persistence;
```

### `CompilationMode.OnlyRun`

仅在内存中编译并运行，不提供标准 PDB 调试。

```csharp
var value = CompilationMode.OnlyRun;
```

### `CompilationMode.Dynamic`

编译为动态方法，用于常规高性能执行。

```csharp
var value = CompilationMode.Dynamic;
```
