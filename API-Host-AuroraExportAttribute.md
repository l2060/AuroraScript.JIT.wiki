# AuroraExportAttribute

标记要生成脚本导出的 Core 方法、构造函数或 `public static readonly double` 字段。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

Core 方法可以是 Type 上的静态成员或实例成员，并可前缀 `ScriptContext ctx` 与 `ScriptObject thisObject`。`Target` 默认是 `Auto`：CLR static 成员属于脚本 Type，CLR instance 成员属于脚本实例。值接收者类型上的 static Core 可用 `Target = AuroraExportTarget.Instance` 显式成为脚本实例成员，其第一个业务参数是原始 CLR 接收者。无参构造函数用于至多一个 public 构造函数，以启用脚本 `new`。脚本参数支持 `double`、`int`、`bool`、`string`、`ScriptDatum`、`ScriptObject` 子类、尾部默认值，以及 `params double[]` / `params ScriptDatum[]`。CLR `void` 返回是过程：直调语句不物化结果，动态或导出调用观察到脚本 `null`。`params` 导出只生成 Datum 适配器，不是直调候选。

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
- `AuroraExportTarget Target` — 脚本成员归属；`Auto` 按 CLR static/instance 推断，`Type` 显式属于 Type 对象，`Instance` 显式属于实例。
- `string DynamicAdapter` — 可选的已有动态适配器名。可用于普通对象或值接收者的实例/静态导出：动态形状走该回调，固定 Core 仍可供编译器直调。省略时按常规强制转换与失败规则生成入口。等元数重载与依赖证明的签名必须共享显式兼容适配器。
- `bool IsGetter` — 将零参实例 Core 导出为属性 getter。
- `bool IsSetter` — 将一个必需脚本参数且返回 `void` 的实例 Core 导出为同名属性 setter；不可变 `NativeReceiverType` 不支持 setter。
- `bool RequiresIndexProof` — 仅在实参 0 已证明为接收者范围内的索引时绑定该签名。

普通实例方法注册在 NativeType 的冻结原型上，属性不可写且不可枚举。原生字段和 `IsGetter`/`IsSetter` 导出不作为原型方法注册，而是通过生成的实例属性访问重写处理。

## 参见

- [AuroraExportTarget](API-Host-AuroraExportTarget)
- [AuroraNativeTypeAttribute](API-Host-AuroraNativeTypeAttribute)
