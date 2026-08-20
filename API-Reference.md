# API 参考

> API Reference

适用版本：**4.0.0**。

> Applies to **4.0.0**.

[返回首页](Home)

> [Back to Home](Home)

<details open>
<summary>API 目录 · API Directory</summary>

- [脚本 API](API-Script-Reference)
  > [Script API](API-Script-Reference)
- [.NET 宿主 API](API-Host-Reference)
  > [.NET Host API](API-Host-Reference)
- [TDoc 类型文档格式](Typed-Document)
  > [TDoc Typed Document Format](Typed-Document)
- [MCP 工具与资源](Tooling-MCP)
  > [MCP Tools and Resources](Tooling-MCP)

</details>

## 使用方式

> How to Use This Reference

这里是 AuroraScript 公开契约的入口，而不是一篇堆叠所有 API 的长文。

> This is the entry point for AuroraScript's public contracts, rather than one giant page containing every API.

- [脚本 API](API-Script-Reference)覆盖每个脚本全局对象、构造器、静态成员和实例成员。
  > [Script API](API-Script-Reference) covers every script global, constructor, static member, and instance member.
- [.NET 宿主 API](API-Host-Reference)覆盖引擎、配置、Domain、源码解析、CLR 互操作、诊断和运行时值。
  > [.NET Host API](API-Host-Reference) covers the engine, configuration, domains, source resolution, CLR interop, diagnostics, and runtime values.
- [TDoc 类型文档格式](Typed-Document)说明文本语法、类型保真、只读属性、CLR/CIL 注册边界和脚本/宿主入口。
  > [TDoc Typed Document Format](Typed-Document) explains text syntax, type fidelity, read-only properties, CLR/CIL registration boundaries, and script/host entry points.
- [MCP](Tooling-MCP)说明工具、资源、输入、输出和调用示例。
  > [MCP](Tooling-MCP) documents tools, resources, inputs, outputs, and invocation examples.

成员页统一包含签名、`Parameters:`、`Returns`、边界行为、简单代码样例和相关 API。脚本 API 示例使用 AuroraScript；宿主 API 示例使用 C#。

> Member pages consistently include signatures, `Parameters:`, `Returns`, boundary behavior, a simple code sample, and related APIs. Script API samples use AuroraScript; host API samples use C#.
