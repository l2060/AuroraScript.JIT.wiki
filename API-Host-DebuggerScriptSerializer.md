# DebuggerScriptSerializer

面向调试器检查的 JSON 序列化器变体。

命名空间：`AuroraScript.Runtime.Serialization`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`DebuggerScriptSerializer` 是 [ScriptJsonSerializer](API-Host-ScriptJsonSerializer) 的实现，面向检查而非数据交换。通过基类 API 使用，或通过 `EngineOptions.WithRuntime` 安装为运行时序列化器。

> [!NOTE]
> 架构未记录此类型的额外公共成员；其表面是继承的 `ScriptJsonSerializer` API。

## 快速参考

`DebuggerScriptSerializer` 的最小用法。

```csharp
ScriptJsonSerializer serializer = new DebuggerScriptSerializer();
var json = serializer.Serialize(ScriptDatum.FromNumber(42));
```

## 相关 API

- [ScriptJsonSerializer](API-Host-ScriptJsonSerializer)
- [StandardScriptJsonSerializer](API-Host-StandardScriptJsonSerializer)
