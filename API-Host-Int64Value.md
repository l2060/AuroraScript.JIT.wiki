# Int64Value

精确有符号 64 位整数的不可变对象视图。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

`ScriptDatum.ToObject` 在 `Kind` 为 `ValueKind.Int64` 时返回此包装。脚本 `typeof` 为 `"int64"`。优先使用 `ScriptDatum.FromInt64` / `.Int64`，不要把它当成可变对象。

```csharp
var boxed = (Int64Value)ScriptDatum.ToObject(ScriptDatum.FromInt64(long.MinValue));
Console.WriteLine(boxed.Value);
```

## 成员

| 成员 | 签名 | 说明 |
| --- | --- | --- |
| 构造函数 | `Int64Value(long value)` | 包装一个精确 `long`。 |
| `Value` | `long Value` | 只读载荷。 |
| `FormatString` | `static string FormatString(long value)` / `FormatString(long value, int radix)` | 脚本 `toString`。无参为不变区域性十进制；`radix == 16` 为全部 64 位大写十六进制；其它进制仍为十进制。不经 `double`。 |
