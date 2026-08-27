# 开发、测试与贡献

一致地构建、测试、基准测试并文档化 AuroraScript 变更。

适用于 **4.0.0**。

[首页](Home) · [性能与基准测试](Performance-and-Benchmarks)

<details>
<summary>本页目录</summary>

- [本地构建](#本地构建)
- [测试](#测试)
- [文档与 Schema](#文档与-schema)
- [提交前检查](#提交前检查)
- [后续步骤](#后续步骤)

</details>

## 本地构建

主库、测试与语言工具均为 .NET 项目。先还原依赖，再构建所需项目。

```bash
dotnet build src/AuroraScript.csproj -c Release
dotnet build language-tools/AuroraScript.Mcp/AuroraScript.Mcp.csproj -c Release
dotnet build language-tools/AuroraScript.VisualStudio/AuroraScript.VisualStudio.csproj -c Release
```

## 测试

功能测试项目目标框架为 `net8.0`、`net9.0` 和 `net10.0`。运行各目标前请在本地安装对应运行时。

```bash
dotnet test tests/AuroraScript.Tests/AuroraScript.Tests.csproj -c Release
```

添加或变更语言语义时，覆盖正常路径、诊断、跨模块行为与可观察边界条件。不要在功能测试中编码时序断言；通过基准测试检测性能回归。

## 文档与 Schema

`documents/` 是面向工具链与 MCP 的打包语言材料。变更公开 API 或语言特性时，同步更新对应 schema、示例与 Wiki；避免只更新 README 或只更新代码。宿主原生导出变更时同步 [宿主原生导出](Host-Native-Exports)、`documents/docs/host-integration.md` 与 `schema/host-api.json`。

## 提交前检查

- 构建并测试所有受影响项目。
- 变更热路径时运行相关基准测试，或至少运行 `--smoke`。
- 检查 Wiki 链接、版本与 API 页面是否同步。
- 不要提交 `bin/`、`obj/`、本地发布文件夹或机器特定配置。

## 后续步骤

- [性能与基准测试](Performance-and-Benchmarks) 了解基准命令与基线。
- [工具链](Tooling) 了解语言工具集成。
