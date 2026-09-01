# AuroraScript for Visual Studio

在 Visual Studio 中安装 AuroraScript 语言编辑和源码级调试支持。

适用于 **4.0.0**。

[首页](Home) · [工具](Tooling)

<details>
<summary>本页目录</summary>

- [安装](#安装)
- [功能](#功能)
- [常见问题](#常见问题)
- [后续步骤](#后续步骤)

</details>

## 安装

获取已发布的 `.vsix`，双击安装，关闭正在运行的 Visual Studio 实例，并按安装程序提示操作。安装后重新打开 `.as` 文件。

```powershell
# 从源码构建 VSIX
dotnet build language-tools/AuroraScript.VisualStudio/AuroraScript.VisualStudio.csproj -c Release
```

从源码构建 VSIX。

## 功能

- 语法着色：打开 `.as` 文件。
- IntelliSense：输入 `Array.`、`Path.`、已声明全局变量，或导入的内置模块别名如 `fs.` / `http.`。
- 诊断：编辑或保存脚本并查看错误列表。
- 悬停：悬停 API 名称。Visual Studio 通过语言服务器的分类文本（`_vs_rawContent`）着色签名；内置文档使用 `declare type` 语法。
- 定义、引用和重命名：使用编辑器标准命令。
- 内置 API 导航：在内置对象或成员上调用 Go To Definition。生成的只读声明位于临时缓存目录，不会把 `%TEMP%` 当成工作区去扫描。
- 可选模块元数据：`import files from "fs";` 和 `import web from "http";` 提供别名感知的补全、悬停、签名和内置声明导航。运行时可用性仍取决于宿主 `EngineOptions.BuiltIns`。
- 脚本调试：对源码级调试使用带 Debug 优化的 `Persistence`。

## 常见问题

若着色正常但补全不可用，请确认 VSIX 版本与 Visual Studio 匹配，且安全软件未隔离捆绑的语言服务器。源码级脚本调试需要 `CompilationMode.Persistence` 和 Debug 设置；`OnlyRun` 不提供等效的调试符号。

## 后续步骤

- [语言服务器](Tooling-Language-Server) — 协议能力。
- [故障排查与安全](Troubleshooting-and-Security) — 补全和调试问题。
