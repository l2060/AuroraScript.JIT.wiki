# AuroraExportAttribute

标记要生成脚本导出的 public static Core 方法或 `readonly double` 字段。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

Core 方法可前缀 `ScriptContext ctx` 与 `ScriptObject thisObject`。脚本参数支持 `double`、`int`、`bool`、`string`、`ScriptDatum`、`ScriptObject` 子类、尾部默认值，以及 `params double[]` / `params ScriptDatum[]`。`params` 导出只生成 Datum 适配器，不是直调候选。

```csharp
[AuroraExport("abs", MatchFailure.ReturnNaN)]
public static double AbsCore(double value) => Math.Abs(value);
```

## 构造函数

```csharp
AuroraExportAttribute(string scriptName)
AuroraExportAttribute(string scriptName, MatchFailure failure)
```

## 属性

- `string ScriptName`
- `MatchFailure Failure`
