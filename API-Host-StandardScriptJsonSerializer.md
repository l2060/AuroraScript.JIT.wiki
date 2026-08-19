# StandardScriptJsonSerializer

默认 JSON 序列化器，按 JSON.stringify 风格处理函数与循环引用。
> Default JSON serializer matching JSON.stringify-style behavior for functions and circular references.

命名空间：`AuroraScript.Runtime.Serialization`。类型：class。

> Namespace: `AuroraScript.Runtime.Serialization`. Kind: class.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

StandardScriptJsonSerializer 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> Default JSON serializer matching JSON.stringify-style behavior for functions and circular references.

## 简单示例

> Simple Example

此类型没有额外列出的公开成员；通过其基类 API 或宿主配置点使用。
> This type has no additional listed public members; use it through its base-type API or a host configuration point.

```csharp
ScriptJsonSerializer serializer = new StandardScriptJsonSerializer();
var json = serializer.Serialize(ScriptDatum.FromNumber(42));
```
