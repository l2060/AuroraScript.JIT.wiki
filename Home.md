# AuroraScript 文档

> AuroraScript documentation

适用版本：**AuroraScript.JIT 4.0.0**。

> Applies to **AuroraScript.JIT 4.0.0**.

[GitHub 仓库](https://github.com/l2060/AuroraScript.JIT)

> [GitHub Repository](https://github.com/l2060/AuroraScript.JIT)

<details open>
<summary>文档目录 · Documentation Directory</summary>

- [快速开始](Getting-Started)
  > [Getting Started](Getting-Started)
- [语言指南](Language-Guide)
  > [Language Guide](Language-Guide)
- [TDoc 类型文档](Typed-Document)
  > [TDoc Typed Document]
- [API 参考](API-Reference)
  > [API Reference](API-Reference)
- [宿主集成](Host-Integration)
  > [Host Integration](Host-Integration)
- [工具链](Tooling)
  > [Tooling](Tooling)
- [性能与基准](Performance-and-Benchmarks)
  > [Performance and Benchmarks](Performance-and-Benchmarks)
- [示例手册](Cookbook)
  > [Cookbook](Cookbook)
- [开发、测试与贡献](Development-and-Testing)
  > [Development, Testing, and Contribution](Development-and-Testing)
- [迁移到 4.0](Migration-to-4.0)
  > [Migration to 4.0](Migration-to-4.0)
- [故障排查与安全边界](Troubleshooting-and-Security)
  > [Troubleshooting and Security Boundaries](Troubleshooting-and-Security)

</details>

## 概览

> Overview

AuroraScript 是嵌入 .NET 宿主程序的轻量脚本引擎。脚本被编译为 CIL，并由 CLR/JIT 执行；它借鉴 JavaScript 的表达式、对象、数组、闭包和模块写法，但**不是 ECMAScript 实现**，也不承诺浏览器或 Node.js 兼容性。

> AuroraScript is a lightweight scripting engine embedded in .NET hosts. Scripts compile to CIL and execute through the CLR/JIT. Its expressions, objects, arrays, closures, and module syntax are JavaScript-inspired, but it is **not an ECMAScript implementation** and does not promise browser or Node.js compatibility.

## 从这里开始

> Start Here

1. 新用户先阅读[快速开始](Getting-Started)。
2. 编写脚本时使用[语言指南](Language-Guide)和[脚本 API 参考](API-Script-Reference)。
3. 在 C# 中嵌入引擎时阅读[宿主集成](Host-Integration)和[.NET Host API 参考](API-Host-Reference)。
4. 使用 AI、MCP、Language Server 或 Visual Studio 时前往[工具链](Tooling)。
5. 需要保留 AuroraScript 类型的配置或持久化数据时阅读[TDoc 类型文档](Typed-Document)。

> 1. New users should begin with [Getting Started](Getting-Started).
> 2. Script authors should use the [Language Guide](Language-Guide) and [Script API Reference](API-Script-Reference).
> 3. .NET hosts should read [Host Integration](Host-Integration) and the [.NET Host API Reference](API-Host-Reference).
> 4. For AI, MCP, the language server, or Visual Studio, see [Tooling](Tooling).
> 5. Read [TDoc Typed Document](Typed-Document) when configuration or persisted data must retain AuroraScript types.

每个脚本 API 对象各有独立页面；每个公开成员都包含用途、参数、返回值、边界行为和可复制的最小示例。

> Each script API object has its own page. Every public member includes its purpose, parameters, return value, boundary behavior, and a copyable minimal example.
