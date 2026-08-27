# MatchLevel

生成 Datum 适配器时的脚本到 Core 强制转换。

命名空间：`AuroraScript.Hosting`。种类：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 值

### `MatchLevel.Weak`

使用 TryGet 辅助（例如字符串到数字解析）。

### `MatchLevel.Exact`

使用精确 `CheckedType` 校验，不匹配则失败。

### `MatchLevel.Strict`

只接受精确的原始 kind，不做弱解析。
