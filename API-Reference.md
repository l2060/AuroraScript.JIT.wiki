# API 参考

适用于 **AuroraScript.JIT 4.0.0**。

[文档首页](Home)

本页是 AuroraScript 公共契约的入口。每个对象或类型有独立页面；按受众选择下方中心即可。

## 参考中心

| 中心 | 受众 | 内容 |
| --- | --- | --- |
| [脚本 API 参考](API-Script-Reference) | 脚本作者 | 全局对象、构造函数、成员；含 [fs](API-fs)、[http](API-http) 可选模块。 |
| [.NET 宿主 API 参考](API-Host-Reference) | 宿主开发者 | 引擎、配置、域、源解析、CLR 互操作、宿主原生导出、运行时值。 |
| [Typed Document (TDoc)](Typed-Document) | 双方 | 序列化格式与脚本/宿主 API。 |

## 语言专题

| 主题 | 内容 |
| --- | --- |
| [类型与强类型](Types-and-Strong-Typing) | `export type`、类型注解、流分析。 |
| [Native 函数](Native-Functions) | `native func` ABI、优化与限制。 |

## 按任务查找

- 查找对象或方法 → [脚本 API 参考](API-Script-Reference)
- 声明自定义类型或优化数值路径 → [类型与强类型](Types-and-Strong-Typing)
- 固定热函数 ABI → [Native 函数](Native-Functions)
- 配置引擎或编译 → [宿主 API · 引擎与配置](API-Host-Reference#引擎与配置)
- 用 C# 实现类型化脚本全局 → [宿主原生导出](Host-Native-Exports)
- NativeType 参与 TDoc → [INativeTypedDocument](API-Host-INativeTypedDocument)
- 绑定执行上下文 → [语言指南 · 执行上下文](Language-Guide#执行上下文)
- 读写 TDoc → [API-TDoc](API-TDoc) · [TDoc 格式](Typed-Document)
- MCP 工具 → [Tooling-MCP](Tooling-MCP)

## 另见

- [语言指南](Language-Guide) · [性能与基准测试](Performance-and-Benchmarks) · [宿主集成](Host-Integration)
