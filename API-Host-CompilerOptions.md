# CompilerOptions

> 源码输入与编译设置
>
> Source input and compilation settings

[.NET Host API 目录](API-Host-Reference)

> [.NET Host API Directory](API-Host-Reference)

## 概述

> Overview

`CompilerOptions` 决定脚本从哪里读取、使用何种编译模式以及并行度。通过 `EngineOptions.WithCompiler` 设置。

> `CompilerOptions` controls where scripts are read from, which compilation mode is used, and parallelism. Set it through `EngineOptions.WithCompiler`.

### 属性

> Properties

- `Default`  
  默认配置。  
  > Default configuration.  
  `var options = CompilerOptions.Default;`
- `Mode`  
  `Dynamic`、`OnlyRun` 或 `Persistence`。  
  > Compilation mode.  
  `builder.Mode = CompilationMode.Dynamic;`
- `ExtName`  
  要枚举的脚本扩展名。  
  > Script extension to enumerate.  
  `builder.ExtName = ".as";`
- `MaxDegreeOfParallelism`  
  模块编译并行度。  
  > Module compilation parallelism.  
  `builder.MaxDegreeOfParallelism = 4;`
- `SourceResolver`  
  入口、`import` 和 `include` 的来源。  
  > Source for entries, imports, and includes.  
  `builder.SourceResolver = ScriptSources.FileSystem("scripts");`

### `CompilerOptionsBuilder` 和 `With...` 方法

> `CompilerOptionsBuilder` and `With...` Methods

**Parameters:**

- `WithMode` 接收 `CompilationMode`。
- `WithExtName` 接收扩展名。
- `WithMaxDegreeOfParallelism` 接收正并行度。
- `WithSourceResolver` 接收 Resolver。
  > `WithMode` takes `CompilationMode`; `WithExtName` an extension; `WithMaxDegreeOfParallelism` positive parallelism; `WithSourceResolver` a resolver.

**Returns**

所有 `With...` 方法返回同一 Builder。
> All `With...` methods return the same builder.

```csharp
var options = EngineOptions.Default.WithCompiler(builder => builder
    .WithMode(CompilationMode.Dynamic)
    .WithExtName(".as")
    .WithMaxDegreeOfParallelism(4)
    .WithSourceResolver(ScriptSources.FileSystem("scripts")));
```
