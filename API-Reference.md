# API 参考

适用于 **AuroraScript.JIT 4.0.0**。

[文档首页](Home)

本页是 AuroraScript 公开契约的入口。参考按受众与契约类型拆分，每个对象或类型都有独立页面，而非汇总为一篇长文。

## 参考中心

| 中心 | 受众 | 内容 |
| --- | --- | --- |
| [脚本 API 参考](API-Script-Reference) | 脚本作者 | 所有脚本全局对象、构造函数、静态成员与实例成员。 |
| [.NET 宿主 API 参考](API-Host-Reference) | .NET 宿主开发者 | 引擎、配置、域、源码解析、CLR 互操作、运行时值、诊断。 |
| [Typed Document (TDoc) 格式](Typed-Document) | 两者 | 文本语法、类型保真、只读属性、CLR/CIL 注册边界、脚本与宿主入口。 |
| [MCP 工具与资源](Tooling-MCP) | AI 客户端与工具链 | 工具、资源、输入、输出与调用示例。 |

## 按任务

- 查询脚本对象、方法或运算符：[脚本 API 参考](API-Script-Reference)。
- 配置编译、优化或输出：[.NET 宿主 API 参考](API-Host-Reference#engine-and-configuration)。
- 从文件、内存或自定义源加载脚本：[.NET 宿主 API 参考](API-Host-Reference#sources-and-resolution)。
- 在脚本与 C# 之间交换值：[.NET 宿主 API 参考](API-Host-Reference#script-values-and-runtime-objects)。
- 向脚本暴露 CLR 类型或回调：[.NET 宿主 API 参考](API-Host-Reference#clr-interop-and-callbacks)。
- 读写类型化文档：[TDoc 脚本 API](API-TDoc) 与 [TDoc 格式](Typed-Document)。
- 诊断编译或运行时故障：[.NET 宿主 API 参考](API-Host-Reference#serialization-diagnostics-and-exceptions)。

## 页面约定

参考页面提供：

- 对应 schema 暴露的完整公开签名，
- 参数类型、可选性与描述，
- 返回值，
- 在重要处的边界、异常或生命周期行为，
- 常见用法的聚焦示例，
- 返回相关参考中心的链接。

脚本 API 示例使用 AuroraScript 编写；宿主 API 示例使用 C# 编写。

## 另见

- [快速入门](Getting-Started)
- [语言指南](Language-Guide)
- [宿主集成](Host-Integration)
- [性能与基准测试](Performance-and-Benchmarks)
