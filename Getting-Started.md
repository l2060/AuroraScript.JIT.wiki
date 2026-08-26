# 快速入门

安装 AuroraScript.JIT，编译你的第一个模块，并从 .NET 宿主执行它。

适用于 **4.0.0**。

[首页](Home) · [宿主集成](Host-Integration) · [语言指南](Language-Guide)

<details>
<summary>本页目录</summary>

- [安装](#installation)
- [你的第一个模块](#your-first-module)
- [后续步骤](#next-steps)

</details>

## 安装

在 .NET 宿主项目中安装 NuGet 包：

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
```

包目标框架为 `net8.0`、`net9.0` 和 `net10.0`。`Dynamic` 与 `OnlyRun` 在三个目标上均可用；`Persistence` 需要 `net9.0` 或更高版本。

## 你的第一个模块

首先创建 `scripts/main.as`。`@module` 必须是第一个有效语句。

```aurorascript
@module(MAIN);

export func main(value) {
    return value + 22;
}
```

然后创建引擎、构建脚本、创建域，并执行导出函数。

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

`AuroraEngine` 负责配置与编译；`ScriptDomain` 是隔离的执行环境，拥有独立的全局对象与模块实例。

## 后续步骤

- 学习模块、函数、闭包与语法：[语言指南](Language-Guide)。
- 注入全局对象、状态或 CLR 类型：[宿主集成](Host-Integration)。
- 查询对象、方法与参数：[脚本 API 参考](API-Script-Reference)。
- 选择编译模式并优化热路径：[性能与基准测试](Performance-and-Benchmarks)。
- 使用 MCP、LSP 或 VSIX：[工具链](Tooling)。
