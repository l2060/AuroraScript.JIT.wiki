# AuroraExportAttribute

标记要生成脚本导出的 Core 方法、构造函数或 `public static readonly double` 字段。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

Core 方法可以是 Type 上的静态成员或实例成员，并可前缀 `ScriptContext ctx` 与 `ScriptObject thisObject`。无参构造函数用于至多一个 public 构造函数，以启用脚本 `new`。脚本参数支持 `double`、`int`、`bool`、`string`、`ScriptDatum`、`ScriptObject` 子类、尾部默认值，以及 `params double[]` / `params ScriptDatum[]`。CLR `void` 返回是过程：直调语句不物化结果，动态或导出调用观察到脚本 `null`。`params` 导出只生成 Datum 适配器，不是直调候选。

```csharp
[AuroraExport("abs", MatchFailure.ReturnNaN)]
public static double AbsCore(double value) => Math.Abs(value);
```

## 构造函数

```csharp
AuroraExportAttribute()
AuroraExportAttribute(string scriptName)
AuroraExportAttribute(string scriptName, MatchFailure failure)
```

## 属性

- `string ScriptName`
- `MatchFailure Failure`
- `string DynamicAdapter` — 可选的已有动态适配器名。省略时按常规强制转换与失败规则生成入口。等元数重载与依赖证明的签名必须共享显式兼容适配器。
- `bool IsGetter` — 将零参、值接收者 Core 导出为只读属性。
- `bool RequiresIndexProof` — 仅在实参 0 已证明为接收者范围内的索引时绑定该签名。
