# 语言服务器

为 LSP 客户端添加诊断、补全、导航、格式化与语义高亮。

适用于 **4.0.0**。

[首页](Home) · [工具链](Tooling)

<details>
<summary>本页目录</summary>

- [启动服务器](#starting-the-server)
- [工作区行为](#workspace-behavior)
- [可用能力](#available-capabilities)
- [后续步骤](#next-steps)

</details>

## 启动服务器

项目当前将语言服务器作为 Visual Studio 扩展的一部分发布。自定义集成时，将构建的可执行文件作为 stdio 服务器运行，且不要向其标准输出写入非 LSP 日志文本。

```bash
dotnet run --project language-tools/AuroraScript.LanguageServer/AuroraScript.LanguageServer.csproj
```

## 工作区行为

服务器索引已打开文件与工作区中的 `.as` 文件。`@global();` 声明文件为宿主全局对象提供诊断、补全与导航；它们不是可导入模块。

```aurorascript
@global();

declare func HOST_ADD(left, right);
declare const HOST_NAME;
```

## 可用能力

- 诊断：打开无效的 `.as` 文件，让客户端显示诊断。
- 补全：在 `Array.` 后请求补全。
- 悬停：悬停 `Path.join` 查看签名与描述。
- 定义：从导入名称或函数调用跳转到定义。
- 格式化：调用客户端的「格式化文档」命令。

相关页面：[语言指南](Language-Guide)、[脚本 API](API-Script-Reference) 与 [Visual Studio 扩展](Tooling-Visual-Studio)。

## 后续步骤

- [语言指南](Language-Guide) 了解语言语义。
- [AuroraScript for Visual Studio](Tooling-Visual-Studio) 了解打包的 Visual Studio 体验。
