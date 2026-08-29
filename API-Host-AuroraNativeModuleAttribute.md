# AuroraNativeModuleAttribute

标记由 `[AuroraExport]` Core 成员生成脚本全局的 `ScriptObject` 部分类。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

声明类型必须是命名空间内的非泛型顶层 `partial` 类，派生自 `ScriptObject`。引用 `AuroraScript.JIT` 即会运行源生成器。若手写实例构造函数，必须调用 `RegisterAuroraExports()`。

```csharp
[AuroraNativeModule("Math")]
public sealed partial class MathSupport : ScriptObject
{
}
```

## 构造函数

```csharp
AuroraNativeModuleAttribute(string globalName)
```

## 属性

- `string GlobalName` — 脚本全局名。
- `bool Writable` — 脚本是否可赋值该全局。
- `bool Enumerable` — 该全局是否可枚举。

## 参见

- [AuroraNativeObjectAttribute](API-Host-AuroraNativeObjectAttribute) — 可实例化的原生对象类型。
