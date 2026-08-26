# 故障排查与安全边界

诊断常见集成故障，并为 AuroraScript 执行定义安全的宿主边界。

适用于 **4.0.0**。

[首页](Home) · [宿主集成](Host-Integration) · [工具链](Tooling)

<details>
<summary>本页目录</summary>

- [模块未找到或相对路径错误](#module-not-found-or-relative-path-errors)
- [构建成功但执行失败](#build-succeeds-but-execution-fails)
- [编辑器无补全或导航](#no-editor-completion-or-navigation)
- [MCP 无法启动或调用](#mcp-cannot-start-or-be-called)
- [运行不可信脚本](#running-untrusted-scripts)
- [推荐隔离方式](#recommended-isolation)
- [后续步骤](#next-steps)

</details>

## 模块未找到或相对路径错误

检查 `@module` 是否为第一个有效语句、入口路径是否相对于 Resolver 根目录，以及 `import` / `include` 目标对 Resolver 是否可见。自定义 Resolver 必须从导入源解析相对路径，而非仅从当前工作目录解析。

## 构建成功但执行失败

首先记录 `AuroraRuntimeException`、脚本堆栈、入口模块名与方法名。确认导出名称正确、域未被释放、宿主全局在创建域时已注入，且调用参数可转换为 `ScriptDatum`。

## 编辑器无补全或导航

确认工作区根目录正确、语言服务器已启动，且未向 stdout 写入额外日志文本。若名称来自宿主，添加可见的 `@global();` 声明文件；声明仅用于静态分析，不会创建运行时全局对象。

## MCP 无法启动或调用

先在终端运行 `aurora-mcp` 确认命令可找到。MCP 通过 stdin/stdout 使用 JSON-RPC；不要向该通道插入启动日志。对于本地发布的可执行文件，使用绝对路径并显式设置工作目录。

## 运行不可信脚本

> [!WARNING]
> AuroraScript 是嵌入式执行引擎，不应被视为安全沙箱。不要向不可信脚本注册可访问文件系统、网络、进程、反射、环境变量或敏感业务对象的 CLR 类型；不要将敏感状态直接放入 `$state` 或可枚举的宿主全局对象。

## 推荐隔离方式

- 为每个租户、请求或规则会话创建隔离的 `ScriptDomain`。
- 仅暴露经过审查的窄 CLR 包装类型与函数。
- 将 Source Resolver 根目录限制为允许的目录或内存源。
- 在宿主侧强制执行脚本大小、执行时间与并发限制。
- 部署前使用 `aurora_check_script`、`aurora_check_file` 与项目测试验证脚本。

## 后续步骤

- [宿主集成](Host-Integration) 了解安全的引擎与域配置。
- [工具链](Tooling) 了解 MCP、LSP 与 Visual Studio 配置。
