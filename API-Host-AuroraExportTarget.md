# AuroraExportTarget

指定 `[AuroraExport]` 成员在脚本 API 中属于 Type 对象还是实例。

命名空间：`AuroraScript.Hosting`。类型：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 值

- `Auto` — 默认值。CLR static 成员导出到脚本 Type 对象，CLR instance 成员导出到脚本实例。
- `Type` — 显式导出到脚本 Type 对象；CLR 成员必须是 static。
- `Instance` — 显式导出到脚本实例。普通 NativeType 使用 CLR instance 成员；设置了 `AuroraNativeType.NativeReceiverType` 时，使用 static Core，并把可选 `ScriptContext` 后的第一个参数作为原始 CLR 接收者。

```csharp
[AuroraNativeType("String", NativeReceiverType = typeof(string))]
public sealed partial class StringValue
{
    [AuroraExport("trim", Target = AuroraExportTarget.Instance)]
    public static string TrimCore(string value) => value.Trim();

    [AuroraExport("compare", Target = AuroraExportTarget.Type)]
    public static int CompareCore(string left, string right) =>
        string.CompareOrdinal(left, right);
}
```

`Target` 只描述脚本成员归属，不改变 CLR 调用形式。构造函数不能设置 `Target`。

## 参见

- [AuroraExportAttribute](API-Host-AuroraExportAttribute)
- [AuroraNativeTypeAttribute](API-Host-AuroraNativeTypeAttribute)
- [宿主原生导出](Host-Native-Exports)
