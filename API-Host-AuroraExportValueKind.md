# AuroraExportValueKind

生成程序集目录特性记录的原生表示。

命名空间：`AuroraScript.Hosting`。种类：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

宿主代码不要手写该枚举到自定义特性上；由源生成器填入 `[AuroraGeneratedExport]`。

## 值

- `Void` — CLR `void`。直调语句不产生结果；动态调用观察到脚本 `null`。
- `Number` — CLR `double`
- `Int32` — CLR `int`，脚本中仍为 number
- `Boolean`
- `String`
- `Object` — `ScriptObject` 引用
- `Datum` — `ScriptDatum`
