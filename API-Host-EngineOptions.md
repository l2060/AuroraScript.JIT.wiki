# EngineOptions

编译器、运行时、优化和输出行为的不可变根配置。

命名空间：`AuroraScript`。类型：record。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`EngineOptions` 是不可变 record。从 `Default` 开始并调用 `With...` 方法；每个回调仅修改其构建器并返回新选项，而不更改原始实例。

通过 `Runtime`、`Compiler`、`Optimization` 和 `Output` 读取冻结的子 record。

## 快速参考

`EngineOptions` 的最小用法。

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.SourceResolver = ScriptSources.FileSystem("./scripts"));

var engine = new AuroraEngine(options);
```

## 字段

### `Default`

```csharp
static readonly EngineOptions Default
```

默认根配置。

**参数**

无。

**返回值**

返回 `EngineOptions`。

```csharp
var options = EngineOptions.Default;
```

## 属性

### `Runtime`

```csharp
RuntimeOptions Runtime
```

冻结的运行时配置。

**参数**

无。

**返回值**

返回 [RuntimeOptions](API-Host-RuntimeOptions)。

```csharp
var hotReload = EngineOptions.Default.Runtime.EnableHotReload;
```

### `Compiler`

```csharp
CompilerOptions Compiler
```

冻结的编译器配置。

**参数**

无。

**返回值**

返回 [CompilerOptions](API-Host-CompilerOptions)。

```csharp
var mode = EngineOptions.Default.Compiler.Mode;
```

### `Optimization`

```csharp
OptimizationOptions Optimization
```

冻结的优化配置。

**参数**

无。

**返回值**

返回 [OptimizationOptions](API-Host-OptimizationOptions)。

```csharp
var optimization = EngineOptions.Default.Optimization;
```

### `Output`

```csharp
OutputOptions Output
```

冻结的输出配置。

**参数**

无。

**返回值**

返回 [OutputOptions](API-Host-OutputOptions)。

```csharp
var output = EngineOptions.Default.Output;
```

## 方法

每个 `With...` 方法返回新的 `EngineOptions`；原始实例不变。

### `WithCompiler`

```csharp
EngineOptions WithCompiler(Action<CompilerOptionsBuilder> configure)
```

返回应用了编译器设置的新选项。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `configure` | `Action<CompilerOptionsBuilder>` | 是 | 接收 [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder) 的回调。 |

**返回值**

返回新的 `EngineOptions`。

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.Mode = CompilationMode.Dynamic);
```

### `WithRuntime`

```csharp
EngineOptions WithRuntime(Action<RuntimeOptionsBuilder> configure)
```

返回应用了运行时设置的新选项。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `configure` | `Action<RuntimeOptionsBuilder>` | 是 | 接收 [RuntimeOptionsBuilder](API-Host-RuntimeOptionsBuilder) 的回调。 |

**返回值**

返回新的 `EngineOptions`。

```csharp
var options = EngineOptions.Default.WithRuntime(builder =>
    builder.HotReload = false);
```

### `WithOptimization`

```csharp
EngineOptions WithOptimization(Action<OptimizationOptionsBuilder> configure)
```

返回应用了优化设置的新选项。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `configure` | `Action<OptimizationOptionsBuilder>` | 是 | 接收 [OptimizationOptionsBuilder](API-Host-OptimizationOptionsBuilder) 的回调。 |

**返回值**

返回新的 `EngineOptions`。

```csharp
var options = EngineOptions.Default.WithOptimization(builder =>
    builder.AutoModuleDirectCall = true);
```

### `WithOutput`

```csharp
EngineOptions WithOutput(Action<OutputOptionsBuilder> configure)
```

返回应用了输出设置的新选项。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `configure` | `Action<OutputOptionsBuilder>` | 是 | 接收 [OutputOptionsBuilder](API-Host-OutputOptionsBuilder) 的回调。 |

**返回值**

返回新的 `EngineOptions`。

```csharp
var options = EngineOptions.Default.WithOutput(builder =>
    builder.AssemblyFile = "generated/AuroraScripts.dll");
```
