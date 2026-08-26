# AuroraScript.JIT 文档

AuroraScript 是面向 .NET 宿主的轻量级脚本引擎：脚本会编译为 CIL，并由 CLR/JIT 执行。

其表达式、对象、数组、闭包和模块语法受 JavaScript 启发，但 AuroraScript **并非 ECMAScript 实现**，也不承诺与浏览器或 Node.js 兼容。

适用于 **AuroraScript.JIT 4.0.0** · [GitHub 仓库](https://github.com/l2060/AuroraScript.JIT)

## 从这里开始

| 如果你是 | 从这里开始 | 然后阅读 |
| --- | --- | --- |
| AuroraScript 新手 | [快速入门](Getting-Started) | [语言指南](Language-Guide) |
| 编写脚本 | [语言指南](Language-Guide) | [脚本 API 参考](API-Script-Reference) |
| 在 C# 中嵌入引擎 | [宿主集成](Host-Integration) | [.NET 宿主 API 参考](API-Host-Reference) |
| 存储类型化配置或数据 | [Typed Document (TDoc)](Typed-Document) | [TDoc 脚本 API](API-TDoc) |
| 连接 AI 客户端或编辑器 | [工具链](Tooling) | [MCP 服务器](Tooling-MCP) |
| 升级现有集成 | [迁移至 4.0](Migration-to-4.0) | [故障排查与安全边界](Troubleshooting-and-Security) |

## 学习

- [快速入门](Getting-Started) — 安装包、编译模块、运行导出函数。
- [语言指南](Language-Guide) — 模块、导入、函数、闭包与语法规则。
- [Typed Document (TDoc)](Typed-Document) — 保留 AuroraScript 类型的文本格式。
- [Cookbook](Cookbook) — 面向任务的简短示例。

## 构建

- [宿主集成](Host-Integration) — 引擎选项、域、全局对象、状态与 CLR 互操作。
- [性能与基准测试](Performance-and-Benchmarks) — 编译模式、优化设置与实测结果。
- [故障排查与安全边界](Troubleshooting-and-Security) — 诊断故障并理解沙箱限制。

## API 参考

- [API 参考](API-Reference) — 所有公开契约的入口。
- [脚本 API 参考](API-Script-Reference) — 脚本全局对象、构造函数、静态与实例成员。
- [.NET 宿主 API 参考](API-Host-Reference) — 宿主类型、选项、运行时值与诊断。
- [fs 原生模块](API-fs) · [http 原生模块](API-http) — 宿主可选启用的文件系统与 HTTP 客户端。

## 工具链

- [工具链](Tooling) — 仓库随附语言工具的概览。
- [MCP 服务器](Tooling-MCP) — 面向 AI 客户端的文档、API 查询、验证与执行。
- [语言服务器](Tooling-Language-Server) — 面向 LSP 客户端的诊断、补全、悬停与导航。
- [Visual Studio 扩展](Tooling-Visual-Studio) — 脚本编辑、导航与调试集成。

## 项目

- [开发、测试与贡献](Development-and-Testing) — 构建解决方案并运行测试。
- [迁移至 4.0](Migration-to-4.0) — 破坏性变更与升级步骤。

## 版本信息

- 本文档适用于 **AuroraScript.JIT 4.0.0**。
- 包目标框架为 `net8.0`、`net9.0` 和 `net10.0`。
- `Dynamic` 与 `OnlyRun` 编译模式在三个目标上均可用；`Persistence` 需要 `net9.0` 或更高版本。

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
```

基于 [MIT License](https://github.com/l2060/AuroraScript.JIT/blob/master/LICENSE) 授权。
