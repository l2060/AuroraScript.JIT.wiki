# AuroraNativeObjectAttribute

标记可被脚本 `new` 实例化的宿主原生对象类型。实例字段与方法由 `[AuroraExport]` 成员生成。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

声明类型必须是命名空间内的 **public sealed partial** 顶层类，并派生自 [`AuroraNativeObject`](API-Host-AuroraNativeObject)。原生字段保持 CLR 存储，不进入 HiddenClass 槽位；实例使用普通 `Object` 原型，没有按类型划分的原生原型。

```csharp
[AuroraNativeObject("Vec2")]
public sealed partial class Vec2 : AuroraNativeObject
{
    [AuroraExport("x")] public double X;
    [AuroraExport("y")] public double Y;

    public Vec2(double x, double y)
    {
        X = x;
        Y = y;
    }

    [AuroraExport("length")]
    public double LengthCore() => Math.Sqrt((X * X) + (Y * Y));
}
```

在 domain 或引擎全局上注册生成的构造函数：

```csharp
Vec2.Register(global);
```

脚本侧即可构造并使用实例：

```as
var vec = new Vec2(3, 4);
return vec.length();
```

## 构造函数

```csharp
AuroraNativeObjectAttribute(string typeName)
```

## 属性

- `string TypeName` — 脚本构造器名，同时也是 `typeof` 名，例如 `Vec2`。

## 规则

- 实例字段必须是 public 的 `double`、`int`、`bool` 或 `string`。
- 实例方法使用与 `[AuroraNativeModule]` 相同的 Core 签名，但没有 `thisObject` 参数。
- 手写构造函数无需特殊的 `base(...)` 调用；存在多个构造函数时用 `[AuroraExport]` 标记其中一个 public 构造函数。
- 编译期已证明接收者类型时，成员访问直接绑定 CLR 构造函数、字段与方法，见[宿主原生导出](Host-Native-Exports#可实例化的原生对象)。

## 参见

- [AuroraNativeObject](API-Host-AuroraNativeObject) — 基类。
- [AuroraNativeModuleAttribute](API-Host-AuroraNativeModuleAttribute) — 单例式脚本全局。
