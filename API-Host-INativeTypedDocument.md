# INativeTypedDocument

NativeType 参与 TDoc 的读写契约。

命名空间：`AuroraScript.Runtime.Serialization`。种类：interface。适用于 **4.0.0**。

[返回 .NET Host API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports) · [Typed Document](Typed-Document)

## 概述

在 `[AuroraNativeType]` 的 `ScriptObject` 实例类型上实现本接口，并把类型列入 `CompilerOptionsBuilder.WithNativeTypes`。脚本 `tdoc Vec2 { ... }` / `tdoc Vec2 [ ... ]` / `tdoc Flag false` 以及宿主 `TDoc.parse` / `TDoc.stringify` 会直接构造该 NativeType，而不是 `ClrInstanceObject`。

类型名前缀来自 `[AuroraNativeType]`，经引擎 catalog 解析。构造由 NativeType 生成器补上：无用户构造函数时生成无参构造，否则生成 `CreateTypedDocument()`。仅当空实例需要额外初始化时才手写该工厂。

```csharp
[AuroraNativeType("Vec2")]
public sealed partial class Vec2 : ScriptObject, INativeTypedDocument
{
    [AuroraExport("x")] public double X;
    [AuroraExport("y")] public double Y;

    [AuroraExport]
    public Vec2(double x, double y)
    {
        X = x;
        Y = y;
    }

    public void WriteTypedDocument(ref TypedDocumentOutput output)
    {
        output.WriteElement(X);
        output.WriteElement(Y);
    }

    public void ReadTypedDocument(ref TypedDocumentInput input)
    {
        if (input.IsElement)
        {
            switch (input.ElementIndex)
            {
                case 0: X = input.Value.Number; return;
                case 1: Y = input.Value.Number; return;
                default: throw input.Error("Vec2 requires two numbers.");
            }
        }

        switch (input.MemberName)
        {
            case "x": X = input.Value.Number; return;
            case "y": Y = input.Value.Number; return;
            default: throw input.Error("Unknown Vec2 member.");
        }
    }
}
```

标量形态用 `WriteValue`：

```csharp
[AuroraNativeType("Flag")]
public sealed partial class Flag : ScriptObject, INativeTypedDocument
{
    [AuroraExport("value")] public bool Value;

    [AuroraExport]
    public Flag(bool value) => Value = value;

    public void WriteTypedDocument(ref TypedDocumentOutput output) =>
        output.WriteValue(Value);

    public void ReadTypedDocument(ref TypedDocumentInput input)
    {
        if (input.IsValue)
        {
            Value = input.Value.Boolean;
            return;
        }

        if (input.IsMember && input.MemberName == "value")
        {
            Value = input.Value.Boolean;
            return;
        }

        throw input.Error("Flag requires a boolean value.");
    }
}
```

## 方法

### `WriteTypedDocument`

```csharp
void WriteTypedDocument(ref TypedDocumentOutput output)
```

把当前实例写成 TDoc 对象体、数组体或标量体。第一次 `WriteMember` 锁定对象形态（`Vec2 {x 3,y 4}`）；第一次 `WriteElement` 锁定数组形态（`Vec2 [3,4]`）；第一次 `WriteValue` 锁定标量形态（`User "a,b,c"`、`State 1`、`Flag false`）。同一次写入不要混用。`WriteValue` 只接受 null、boolean、number、string。

### `ReadTypedDocument`

```csharp
void ReadTypedDocument(ref TypedDocumentInput input)
```

读取一个已解析的对象成员、数组元素或标量值。用 `IsMember` / `IsElement` / `IsValue`、`MemberName` / `ElementIndex` 和 `Value`。非法名字、下标或 `readonly` 应抛出 `TypedDocumentException`，可用 `input.Error(message)`。

## 相关 API

- [TypedDocumentOutput](API-Host-TypedDocumentOutput)
- [TypedDocumentInput](API-Host-TypedDocumentInput)
- [TypedDocumentException](API-Host-TypedDocumentException)
- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
