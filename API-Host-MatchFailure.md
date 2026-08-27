# MatchFailure

生成的导出无法强制转换参数时的适配器行为。

命名空间：`AuroraScript.Hosting`。种类：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 值

### `MatchFailure.Default`

由 Core 返回类型推断：数值为 `NaN`，否则为 `null`。

### `MatchFailure.ReturnNaN`

返回脚本数值 `NaN`。

### `MatchFailure.ReturnNull`

返回脚本 `null`。

### `MatchFailure.Throw`

抛出 `AuroraRuntimeException`。
