# 工具链

根据工作流选择 AuroraScript MCP 服务器、语言服务器或 Visual Studio 扩展。

适用于 **4.0.0**。

[首页](Home)

<details>
<summary>本页目录</summary>

- [工具目录](#tool-directory)
- [安全说明](#security-note)
- [后续步骤](#next-steps)

</details>

## 工具目录

AuroraScript 语言工具位于仓库的 `language-tools/`。各工具共享解析、语义索引、诊断与定义支持；语言材料来自打包的 `documents/` 目录。

- [MCP 服务器](Tooling-MCP)：为 AI 客户端提供文档、API 查询、验证与执行能力。
- [语言服务器](Tooling-Language-Server)：为 LSP 客户端提供诊断、补全、悬停与导航。
- [Visual Studio 扩展](Tooling-Visual-Studio)：提供脚本编辑、导航与调试集成。

## 安全说明

> [!WARNING]
> 工具可处理脚本并可能访问本地文件。仅对受信任的工作区启用具备执行或文件访问能力的配置。

## 后续步骤

- [MCP 服务器](Tooling-MCP) 用于 AI 辅助文档、检查与执行。
- [语言服务器](Tooling-Language-Server) 用于 LSP 集成。
- [AuroraScript for Visual Studio](Tooling-Visual-Studio) 用于 VSIX 工作流。
