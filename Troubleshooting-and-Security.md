# 故障排查与安全边界

诊断常见集成故障，并为 AuroraScript 执行定义安全的宿主边界。

适用于 **4.0.0**。

[首页](Home) · [宿主集成](Host-Integration) · [工具](Tooling)

<details>
<summary>本页目录</summary>

- [模块未找到或相对路径错误](#模块未找到或相对路径错误)
- [构建成功但执行失败](#构建成功但执行失败)
- [编辑器无补全或导航](#编辑器无补全或导航)
- [MCP 无法启动或调用](#mcp-无法启动或调用)
- [运行不可信脚本](#运行不可信脚本)
- [推荐隔离方式](#推荐隔离方式)
- [后续步骤](#后续步骤)

</details>

## 模块未找到或相对路径错误

对于 `import` 或 `include` 失败，检查入口路径是否相对于 Resolver 根，且依赖对 Resolver 可见。自定义 resolver 必须从导入源解析相对路径，而非仅从当前工作目录。依赖解析使用路径，不需要 `@module`。

对于 `ScriptDomain.Execute`、`GetMethod` 或 `GetModule`，确认目标源将其第一个有效语句显式声明为所请求的 `@module(NAME);`。匿名模块没有文件名推导的回退名称，无法通过宿主名称选择。

对于脚本 `global.getModule("NAME")`，确认模块属于已编译图、已加载到当前 domain，且显式声明了该确切名称。缺失或匿名模块返回 `null`。不要使用 `global.modules["NAME"]`；该注册表按解析后的源 `FullPath` 键控。

## 构建成功但执行失败

首先记录 `AuroraRuntimeException`、脚本堆栈、显式入口模块名和方法名。确认 `@module` 与宿主调用匹配、导出名称正确、domain 未被 dispose、宿主全局变量在创建 domain 时已注入，且调用参数可转换为 `ScriptDatum`。

## 编辑器无补全或导航

确认工作区根正确、Language Server 已启动，且没有额外日志文本写入 stdout。若名称来自宿主，添加可见的 `@global();` 声明文件；它仅用于静态分析，不会创建运行时全局变量。

## MCP 无法启动或调用

先在终端运行 `aurora-mcp` 确认命令可找到。MCP 通过 stdin/stdout 使用 JSON-RPC；不要向该通道插入启动日志。对于本地发布的可执行文件，使用绝对路径并显式设置工作目录。

## 运行不可信脚本

> [!WARNING]
> AuroraScript 是嵌入式执行引擎，不得视为安全沙箱。不要向不可信脚本注册可访问文件系统、网络、进程、反射、环境变量或敏感业务对象的 CLR 类型；不要将敏感状态直接放入 `UserState` / `context` 别名或可枚举的宿主全局变量。

## 推荐隔离方式

- 为每个租户、请求或规则会话创建隔离的 `ScriptDomain`。
- 仅暴露窄化、明确审查过的 CLR 包装类型和函数。
- 将 Source Resolver 根限制在允许的目录或内存源。
- 在宿主侧强制执行脚本大小、执行时间和并发限制。
- 部署前用 `aurora_check_script`、`aurora_check_file` 和项目测试验证脚本。

## 后续步骤

- [宿主集成](Host-Integration) — 安全的引擎和 domain 设置。
- [工具](Tooling) — MCP、LSP 和 Visual Studio 配置。
