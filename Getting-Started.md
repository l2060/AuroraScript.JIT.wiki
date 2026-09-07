# 快速入门

安装 AuroraScript.JIT，编译第一个模块，并从 .NET 宿主调用它。

适用于 **4.0.0**。

[首页](Home) · [宿主集成](Host-Integration) · [语言指南](Language-Guide)

## 安装

在 .NET 宿主项目中安装 NuGet 包：

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
```

该包面向 `net8.0`、`net9.0` 和 `net10.0`。`Dynamic` 和 `OnlyRun` 在三个目标上均可用；`Persistence` 需要 `net9.0` 或更高版本。宿主 `[NativeType]` 源生成器打在同一包内，引用 `AuroraScript.JIT` 即可，无需再引分析器包。应用 Type 用 `AddNativeType<T>()`、`WithNativeTypes(...)` 或 `AddNativeTypes(...)` 选出。见[宿主原生导出](Host-Native-Exports)。

## 第一个模块

首先创建 `scripts/main.as`。此入口声明 `@module(MAIN);`，因为宿主将按名称执行它；若存在 `@module`，它必须是第一个有效语句。

```aurorascript
@module(MAIN);

export func main(value) {
    return value + 22;
}
```

然后创建引擎、构建脚本、创建 domain，并执行导出的函数。

```csharp
using AuroraScript;
using AuroraScript.Core;
using AuroraScript.Runtime;

var options = EngineOptions.Default
    .WithCompiler(compiler =>
    {
        compiler.SourceResolver = ScriptSources.FileSystem("./scripts");
        compiler.Mode = CompilationMode.Dynamic;
    });

var engine = new AuroraEngine(options);
await engine.BuildAsync("main.as");

using var domain = engine.CreateDomain();
var result = domain.Execute("MAIN", "main", ScriptDatum.FromNumber(20));
Console.WriteLine(result); // 42
```

`AuroraEngine` 负责配置与编译；`ScriptDomain` 是隔离的执行环境，拥有独立的全局对象和模块实例。

仅通过 `import` 或 `include` 使用的文件可省略 `@module`。它们保持匿名，由解析后的完整源路径标识；AuroraScript 不会从文件名推导默认模块名。脚本可通过 `global.getModule("NAME")` 动态查询已加载的、显式命名的模块；静态依赖仍应使用 `import`。

## 后续步骤

- 学习模块、函数、闭包和语法：[语言指南](Language-Guide)。
- 注入全局变量、状态或 CLR 类型：[宿主集成](Host-Integration)。
- 查阅对象、方法和参数：[脚本 API 参考](API-Script-Reference)。
- 选择编译模式并优化热路径：[性能与基准测试](Performance-and-Benchmarks)。
- 使用 MCP、LSP 或 VSIX：[工具](Tooling)。
