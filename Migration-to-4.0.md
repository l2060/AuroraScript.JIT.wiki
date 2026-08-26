# 迁移至 4.0

将 AuroraScript.JIT 宿主与工具链从 3.x 升级至 4.0.0 并验证兼容性。

适用于 **4.0.0**。

[首页](Home) · [快速入门](Getting-Started)

<details>
<summary>本页目录</summary>

- [更新包与工具](#updating-packages-and-tools)
- [文档入口变更](#documentation-entry-changes)
- [升级验证](#upgrade-validation)
- [查找变更详情](#finding-change-details)
- [后续步骤](#next-steps)

</details>

## 更新包与工具

将 NuGet 包与全局 MCP 工具更新至 `4.0.0`，然后重新构建宿主项目与脚本。

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
dotnet tool update --global AuroraScript.Mcp --version 4.0.0
```

## 文档入口变更

README 现仅保留项目介绍、安装与最小示例。教程、完整 API、基准测试、MCP、语言服务器、Visual Studio 与故障排查内容位于本 Wiki。仓库内 `documents/` 文件夹仍是面向工具链与 MCP 的打包机器可读语言材料。

## 升级验证

1. 还原并重新构建宿主项目。
2. 运行现有脚本测试，尤其关注模块解析、宿主全局、CLR 注册与热更新流程。
3. 若使用自定义 Resolver，确认相对路径仍基于导入源。
4. 若使用 `Persistence`、VSIX 或调试，验证目标 .NET/Visual Studio 环境满足要求。
5. 对热规则进行基准测试；不要将其他机器上的历史绝对耗时当作新版本的结论。

## 查找变更详情

升级前后，以本 Wiki 的对象页、包 schema 与测试结果为准。重新验证依赖 API 参考未列出的运行时实现类型的代码；这些类型不构成长期兼容性承诺。

## 后续步骤

- [快速入门](Getting-Started) 验证最小 4.0 宿主。
- [故障排查与安全](Troubleshooting-and-Security) 处理升级失败。
