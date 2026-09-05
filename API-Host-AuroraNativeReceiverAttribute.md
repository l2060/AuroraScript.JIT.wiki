# AuroraNativeReceiverAttribute

引擎自有原始类型的独立接收者契约：在类型上声明 CLR 存储，在 Core 方法上标记实例操作。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

这不是给宿主替换冻结原型的扩展点。类型级 `AuroraNativeReceiver(typeof(...))` 只支持引擎拥有的 `string`、`double`、`long`、`ulong`。Number 的 `double` 表示还允许 `int` / `uint` Core 特化。

方法级无参 `[AuroraNativeReceiver]` 标明原始实例 Core：可选 `ScriptContext` 之后的第一个参数是原始 CLR 接收者，不是脚本实参。未标记的静态导出仍挂在脚本 Type 对象上，与普通 NativeType 相同。

```csharp
[AuroraNativeType("String", ConstructorFactory = nameof(CreateCore))]
[AuroraNativeReceiver(typeof(string))]
public sealed partial class StringValue
{
    [AuroraExport("trim")]
    [AuroraNativeReceiver]
    public static string TrimCore(string value) => value.Trim();

    [AuroraExport("valueOf")]
    public static string CreateCore(string value = "") => value;
}
```

生成器把成员登记到已有原型上，不创建 `IAuroraNativeInstance` 包装。带静态导出或显式构造工厂的原始类型会得到生成的冻结 Type 与 `Register`。

## 构造函数

```csharp
AuroraNativeReceiverAttribute()
AuroraNativeReceiverAttribute(Type receiverType)
```

## 属性

- `Type ReceiverType` — 类型级声明的 CLR 表示；方法级标记为 `null`。

## 参见

- [AuroraNativeTypeAttribute](API-Host-AuroraNativeTypeAttribute)
- [AuroraExportAttribute](API-Host-AuroraExportAttribute)
- [宿主原生导出](Host-Native-Exports)
