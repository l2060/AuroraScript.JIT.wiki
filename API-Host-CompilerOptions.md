# CompilerOptions

编译器输入和编译模式设置。

命名空间：`AuroraScript`。类型：record。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompilerOptions` 控制脚本的读取来源、使用的编译模式以及模块编译并行度。该 record 是不可变的；通过 `EngineOptions.WithCompiler` 设置，它会将 [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder) 传递给回调。

## 快速参考

`CompilerOptions` 的最小用法。

```csharp
var options = EngineOptions.Default.WithCompiler(builder => builder
    .WithMode(CompilationMode.Dynamic)
    .WithExtName(".as")
    .WithMaxDegreeOfParallelism(4)
    .WithSourceResolver(ScriptSources.FileSystem("scripts")));
```

## 字段

### `Default`

```csharp
static readonly CompilerOptions Default
```

默认编译器配置。

**参数**

无。

**返回值**

返回 `CompilerOptions`。

```csharp
var options = CompilerOptions.Default;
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
var mode = EngineOptions.Default.Compiler.Mode;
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
var extension = EngineOptions.Default.Compiler.ExtName;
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
var parallelism = EngineOptions.Default.Compiler.MaxDegreeOfParallelism;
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
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.SourceResolver = ScriptSources.FileSystem("scripts"));
```

### `HostExportAssemblies`

```csharp
IReadOnlyList<Assembly> HostExportAssemblies
```

含有生成的 `[AuroraGeneratedExport]` / `[AuroraGeneratedConstant]` / `[AuroraGeneratedNativeObject]` 的额外程序集，参与编译器直调目录扫描。引擎程序集始终扫描，默认列表为空。运行时全局仍须单独 `Define` 或调用生成的 `Register`。源生成器已包含在 `AuroraScript.JIT` 包中。

**参数**

无。

**返回值**

返回 `Assembly` 的只读列表。

```csharp
var options = EngineOptions.Default.WithCompiler(builder =>
    builder.WithHostExportAssemblies(typeof(MyExports).Assembly));
```
