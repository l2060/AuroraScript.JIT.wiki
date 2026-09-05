# UInt64Value

精确无符号 64 位整数的不可变对象视图。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

`ScriptDatum.ToObject` 在 `Kind` 为 `ValueKind.UInt64` 时返回此包装。脚本 `typeof` 为 `"uint64"`。优先使用 `ScriptDatum.FromUInt64` / `.UInt64`。

```csharp
var boxed = (UInt64Value)ScriptDatum.ToObject(ScriptDatum.FromUInt64(ulong.MaxValue));
Console.WriteLine(boxed.Value);
```

## 成员

| 成员 | 签名 | 说明 |
| --- | --- | --- |
| 构造函数 | `UInt64Value(ulong value)` | 包装一个精确 `ulong`。 |
| `Value` | `ulong Value` | 只读载荷。 |
