# AuroraScript for Visual Studio

在 Visual Studio 中安装 AuroraScript 语言编辑与源码级调试支持。

适用于 **4.0.0**。

[首页](Home) · [工具链](Tooling)

<details>
<summary>本页目录</summary>

- [安装](#installation)
- [功能](#features)
- [常见问题](#common-questions)
- [后续步骤](#next-steps)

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
- IntelliSense：输入 `Array.`、`Path.` 或已声明的全局对象。
- 诊断：编辑或保存脚本并查看错误列表。
- 悬停：悬停 API 名称。
- 定义、引用与重命名：使用编辑器标准命令。
- 内置 API 导航：在内置对象或成员上调用「转到定义」。
- 脚本调试：使用 `Persistence` 与 Debug 优化进行源码级调试。

## 常见问题

若着色正常但补全不可用，请确认 VSIX 版本与 Visual Studio 匹配，且安全软件未隔离捆绑的语言服务器。源码级脚本调试需要 `CompilationMode.Persistence` 与 Debug 设置；`OnlyRun` 不提供等效的调试符号。

## 后续步骤

- [语言服务器](Tooling-Language-Server) 了解协议能力。
- [故障排查与安全](Troubleshooting-and-Security) 处理补全与调试问题。
