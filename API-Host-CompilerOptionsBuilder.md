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

### `NativeTypes`

```csharp
IReadOnlyList<Type> NativeTypes
```

显式启用的应用 NativeType。引擎程序集中的基础设施 Type（`Math`、`JSON`、`TDoc`、`console`、`Conv8`、`HotPatch`）始终扫描。

**参数**

无。

**返回值**

返回 `Type` 的只读列表。

```csharp
builder.NativeTypes = new[] { typeof(StatsSupport), typeof(Vec2) };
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

### `WithNativeTypes`

```csharp
CompilerOptionsBuilder WithNativeTypes(params Type[] nativeTypes)
```

设置要注册到引擎全局并纳入直调目录的应用 NativeType。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `nativeTypes` | `Type[]` | 是 | 标有 `[NativeType]` 的 CLR 类型。 |

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.WithNativeTypes(typeof(StatsSupport), typeof(Vec2));
```

类型必须是 sealed 顶层 `ScriptObject`，带 `[NativeType]` 与生成的 `Register`。`[NativePackage]` 类型会被拒绝。

### `AddNativeType`

```csharp
CompilerOptionsBuilder AddNativeType<T>() where T : ScriptObject
```

向 catalog 追加一个应用 NativeType。已存在的类型会跳过。

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.AddNativeType<StatsSupport>().AddNativeType<Vec2>();
```

### `ClearNativeTypes`

```csharp
CompilerOptionsBuilder ClearNativeTypes()
```

清空已选的应用 NativeType。引擎基础设施 Type 仍然可用。

**返回值**

返回同一 `CompilerOptionsBuilder`。

```csharp
builder.ClearNativeTypes();
```

### `AddNativeTypes`

```csharp
CompilerOptionsBuilder AddNativeTypes()
CompilerOptionsBuilder AddNativeTypes(params Assembly[] assemblies)
```

扫描程序集中所有可选的 public `[NativeType]`（跳过包类型与引擎基础设施）并追加到 catalog。无参重载扫描调用方程序集。
