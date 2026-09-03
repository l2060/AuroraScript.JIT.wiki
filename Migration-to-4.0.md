# 迁移至 4.0

将 AuroraScript.JIT 宿主和工具从 3.x 升级到 4.0.0，并验证兼容性。

适用于 **4.0.0**。

[首页](Home) · [快速入门](Getting-Started)

<details>
<summary>本页目录</summary>

- [更新包与工具](#更新包与工具)
- [文档入口变更](#文档入口变更)
- [模块标识与命名](#模块标识与命名)
- [升级验证](#升级验证)
- [查找变更详情](#查找变更详情)
- [后续步骤](#后续步骤)

</details>

## 更新包与工具

将 NuGet 包和全局 MCP 工具更新到 `4.0.0`，然后重新构建宿主项目和脚本。

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
dotnet tool update --global AuroraScript.Mcp --version 4.0.0
```

## 文档入口变更

README 现仅保留项目介绍、安装和最小示例。教程、完整 API、基准测试、MCP、Language Server、Visual Studio 和故障排查材料均在本 Wiki 中。仓库内 `documents/` 文件夹仍是供工具和 MCP 使用的打包机器可读语言材料。

## 模块标识与命名

模块不再从文件名或 resolver 相对路径获得默认名称。没有 `@module(NAME);` 的源为匿名，仍可通过 `import` 或 `include` 完全使用。仅当宿主代码调用 `ScriptDomain.Execute`、`GetMethod` 或 `GetModule`，或脚本代码动态调用 `global.getModule` 时，才添加显式名称。

编译和运行时注册通过规范化 `ScriptSourceReference.FullPath` 标识模块。仅显式名称参与冲突检查，因此不同目录中的同名文件在保持匿名时有效。热补丁同样针对确切的解析后完整路径，无法通过显式名称选择其他路径的模块。

先前通过 `global.modules["NAME"]` 读取的脚本代码必须改用 `global.getModule("NAME")`。`global.modules` 对象现仅按路径键控；`getModule` 执行显式名称查找而不创建重复注册表项，对匿名或缺失模块返回 `null`。

内置 `$state` 已移除。用模块级 `context name;` 或 `context name as NativeType;` 绑定 `ScriptContext.UserState`。`export native func player() UserState` 的 `$native` 入口返回 CLR `UserState`，而不是 `ScriptDatum`。

公共运行时元数据形状也发生变化：将 `ScriptModule.ModulePath` 和 `ScriptModule.FullPath` 读取替换为 `ScriptModule.Source.ModulePath` 和 `ScriptModule.Source.FullPath`。匿名模块的 `ScriptModule.Name` 可能为 `null`。

## 升级验证

1. 还原并重新构建宿主项目。
2. 运行现有脚本测试，尤其是模块解析、宿主全局变量、CLR 注册和热补丁流程。
3. 为宿主名称 API 或脚本 `global.getModule` 寻址的每个模块添加 `@module`；移除对文件名推导名称或 `global.modules["NAME"]` 的依赖。
4. 若使用自定义 resolver，确认相对路径基于导入源，且返回的 `FullPath` 值为稳定标识。
5. 将 `ScriptModule` 路径访问更新为使用其 `Source` 引用。
6. 若使用 `Persistence`、VSIX 或调试，验证目标 .NET/Visual Studio 环境满足要求。
7. 对热规则进行基准测试；不要将另一台机器的历史绝对耗时作为新版本的结论。

## 查找变更详情

升级前后，以本 Wiki 的对象页、包 schema 和测试结果为准。重新验证依赖 API 参考未列出的运行时实现类型的代码；这些类型不构成长期兼容性承诺。

## 后续步骤

- [快速入门](Getting-Started) — 验证最小 4.0 宿主。
- [故障排查与安全](Troubleshooting-and-Security) — 升级失败排查。
