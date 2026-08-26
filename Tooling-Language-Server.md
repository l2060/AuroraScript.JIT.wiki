# 语言服务器

为 LSP 客户端添加诊断、补全、导航、格式化和语义高亮。

适用于 **4.0.0**。

[首页](Home) · [工具](Tooling)

<details>
<summary>本页目录</summary>

- [启动服务器](#启动服务器)
- [工作区行为](#工作区行为)
- [可用能力](#可用能力)
- [后续步骤](#后续步骤)

</details>

## 启动服务器

项目目前将语言服务器作为 Visual Studio 扩展的一部分发布。对于自定义集成，将构建的可执行文件作为 stdio 服务器运行，不要向其标准输出写入非 LSP 日志文本。

```bash
dotnet run --project language-tools/AuroraScript.LanguageServer/AuroraScript.LanguageServer.csproj
```

## 工作区行为

服务器索引打开的文件和工作区 `.as` 文件。`@global();` 声明文件为宿主全局变量提供诊断、补全和导航；它们不是可导入模块。

```aurorascript
@global();

declare func HOST_ADD(left, right);
declare const HOST_NAME;
```

捆绑的运行时 API 目录也描述可选的 `fs` 和 `http` 模块。裸导入如 `import files from "fs";` 解析编辑器元数据而不产生缺失文件诊断，并提供别名感知的补全、悬停、签名帮助和内置定义文档。这仅是工具元数据；嵌入宿主仍须在 `EngineOptions.BuiltIns` 中启用模块才能执行。

## 可用能力

- 诊断：打开无效的 `.as` 文件，让客户端显示诊断。
- 补全：在 `Array.` 或导入的 `fs` / `http` 别名后请求补全。
- 悬停：悬停 `Path.join` 查看签名和描述。
- 定义：从导入名或函数调用跳转到定义。
- 格式化：调用客户端的 Format Document 命令。

相关页面：[语言指南](Language-Guide)、[脚本 API](API-Script-Reference) 和 [Visual Studio 扩展](Tooling-Visual-Studio)。

## 后续步骤

- [语言指南](Language-Guide) — 语言语义。
- [AuroraScript for Visual Studio](Tooling-Visual-Studio) — 打包的 Visual Studio 体验。
