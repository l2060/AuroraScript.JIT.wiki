# StringPoolingStrategy

已移除。运行时不再提供 CLR 字符串包装池。

命名空间：历史上为 `AuroraScript`。种类：enum（已删除）。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`StringPoolingStrategy`、`RuntimeOptions.StringPooling`、`RuntimeOptionsBuilder.WithStringPooling` 与 `StringValue.Intern` 已从公开 API 中删除。脚本字符串仍由 `StringValue.Of` 包装；没有可配置的驻留策略。
