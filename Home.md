# AuroraScript.JIT 文档

AuroraScript 是面向 .NET 宿主的轻量级脚本引擎：脚本会编译为 CIL，并由 CLR/JIT 执行。

其表达式、对象、数组、闭包和模块语法受 JavaScript 启发，但 AuroraScript **并非 ECMAScript 实现**，也不承诺与浏览器或 Node.js 兼容。

适用于 **AuroraScript.JIT 4.0.0** · [GitHub 仓库](https://github.com/l2060/AuroraScript.JIT)

## 从这里开始

| 如果你是 | 从这里开始 | 然后阅读 |
| --- | --- | --- |
| AuroraScript 新手 | [快速入门](Getting-Started) | [语言指南](Language-Guide) |
| 编写脚本 | [语言指南](Language-Guide) | [类型与强类型](Types-and-Strong-Typing) · [API 参考](API-Reference) |
| 优化热路径 | [类型与强类型](Types-and-Strong-Typing) | [Native 函数](Native-Functions) · [性能与基准测试](Performance-and-Benchmarks) |
| 在 C# 中嵌入引擎 | [宿主集成](Host-Integration) | [宿主原生导出](Host-Native-Exports) · [API 参考](API-Reference) |
| 存储类型化配置或数据 | [Typed Document (TDoc)](Typed-Document) | [TDoc 脚本 API](API-TDoc) |
| 连接 AI 客户端或编辑器 | [工具](Tooling) | [MCP 服务器](Tooling-MCP) |
| 升级现有集成 | [迁移至 4.0](Migration-to-4.0) | [故障排查与安全边界](Troubleshooting-and-Security) |

## 文档地图

| 分类 | 页面 |
| --- | --- |
| 入门 | [快速入门](Getting-Started) · [语言指南](Language-Guide) · [实用手册](Cookbook) |
| 语言专题 | [类型与强类型](Types-and-Strong-Typing) · [Native 函数](Native-Functions) |
| 集成 | [宿主集成](Host-Integration) · [宿主原生导出](Host-Native-Exports) · [性能与基准测试](Performance-and-Benchmarks) · [故障排查](Troubleshooting-and-Security) |
| 参考 | [API 参考](API-Reference) — 脚本 API、宿主 API、TDoc、fs/http |
| 工具 | [工具](Tooling) — MCP、语言服务器、Visual Studio |
| 项目 | [开发、测试与贡献](Development-and-Testing) · [迁移至 4.0](Migration-to-4.0) |

## 版本信息

- 本文档适用于 **AuroraScript.JIT 4.0.0**。
- 包目标框架为 `net8.0`、`net9.0` 和 `net10.0`。
- `Dynamic` 与 `OnlyRun` 编译模式在三个目标上均可用；`Persistence` 需要 `net9.0` 或更高版本。

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
```

基于 [MIT License](https://github.com/l2060/AuroraScript.JIT/blob/master/LICENSE) 授权。
