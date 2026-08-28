# CompilerOptionsBuilder

`EngineOptions.WithCompiler` 使用的可变构建器。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompilerOptionsBuilder` 是传递给 `EngineOptions.WithCompiler` 回调的 [CompilerOptions](API-Host-CompilerOptions) 的可变视图。可以直接赋值属性或链式调用 `With...` 方法；两者在回调返回时产生相同的冻结选项 record。

## 快速参考

`CompilerOptionsBuilder` 的最小用法。

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
{
    builder.Mode = CompilationMode.Dynamic;
    builder.SourceResolver = ScriptSources.FileSystem("./scripts");
});
```

## 构造函数

### `CompilerOptionsBuilder`

```csharp
CompilerOptionsBuilder(CompilerOptions options)
```

从现有编译器选项创建构建器。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `options` | `CompilerOptions` | 是 | 构建器起始的选项。 |

**返回值**

新的 `CompilerOptionsBuilder` 实例。

```csharp
var builder = new CompilerOptionsBuilder(CompilerOptions.Default);
```

## 属性

### `Mode`

```csharp
CompilationMode Mode
```

已编译脚本的发出策略。

**参数**

无。

**返回值**

返回 [CompilationMode](API-Host-CompilationMode)。

```csharp
builder.Mode = CompilationMode.Dynamic;
```

### `ExtName`

```csharp
string ExtName
```

解析器枚举的脚本扩展名。

**参数**

无。

**返回值**

返回 `string`。

```csharp
builder.ExtName = ".as";
```

### `MaxDegreeOfParallelism`

```csharp
int MaxDegreeOfParallelism
```

模块编译并行度。

**参数**

无。

**返回值**

返回 `int`。

```csharp
builder.MaxDegreeOfParallelism = 4;
```

### `SourceResolver`

```csharp
IScriptSourceResolver SourceResolver
```

用于定位和加载入口、import 和 include 源的解析器。

**参数**

无。

**返回值**

返回 [IScriptSourceResolver](API-Host-IScriptSourceResolver)。

```csharp
builder.SourceResolver = ScriptSources.FileSystem("scripts");
```

### `HostExportAssemblies`

```csharp
IReadOnlyList<Assembly> HostExportAssemblies
```

参与编译器直调目录扫描的额外宿主程序集。引擎程序集始终扫描。

**参数**

无。

**返回值**

返回 `Assembly` 的只读列表。

```csharp
builder.HostExportAssemblies = new[] { typeof(MyExports).Assembly };
```

## 方法

每个 `With...` 方法返回同一构建器，因此可以链式调用。

### `WithMode`

```csharp
CompilerOptionsBuilder WithMode(CompilationMode value)
```

设置发出策略。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `CompilationMode` | 是 | 要使用的发出策略。 |

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.WithMode(CompilationMode.Dynamic);
```

### `WithExtName`

```csharp
CompilerOptionsBuilder WithExtName(string value)
```

设置要枚举的脚本扩展名。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `string` | 是 | 脚本扩展名，例如 `.as`。 |

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.WithExtName(".as");
```

### `WithMaxDegreeOfParallelism`

```csharp
CompilerOptionsBuilder WithMaxDegreeOfParallelism(int value)
```

设置模块编译并行度。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `int` | 是 | 正的并行度。 |

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.WithMaxDegreeOfParallelism(4);
```

### `WithSourceResolver`

```csharp
CompilerOptionsBuilder WithSourceResolver(IScriptSourceResolver value)
```

设置用于入口、import 和 include 源的解析器。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `IScriptSourceResolver` | 是 | 要使用的解析器。 |

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
var options = EngineOptions.Default.WithCompiler(builder => builder
    .WithMode(CompilationMode.Dynamic)
    .WithExtName(".as")
    .WithMaxDegreeOfParallelism(4)
    .WithSourceResolver(ScriptSources.FileSystem("scripts")));
```

### `WithHostExportAssemblies`

```csharp
CompilerOptionsBuilder WithHostExportAssemblies(params Assembly[] value)
```

设置参与编译器直调目录扫描的额外宿主程序集。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `Assembly[]` | 是 | 含有生成的宿主导出目录特性的程序集。 |

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.WithHostExportAssemblies(typeof(MyExports).Assembly);
```
