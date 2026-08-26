# StandardScriptJsonSerializer

默认 JSON 序列化器，对函数和循环引用采用与 JSON.stringify 类似的行为。

命名空间：`AuroraScript.Runtime.Serialization`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

默认 JSON 序列化器，对函数和循环引用采用与 JSON.stringify 类似的行为。

## 快速参考

此类型没有额外列出的公共成员；通过其基类 API 或 host 配置点使用。

```csharp
ScriptJsonSerializer serializer = new StandardScriptJsonSerializer();
var json = serializer.Serialize(ScriptDatum.FromNumber(42));
```
