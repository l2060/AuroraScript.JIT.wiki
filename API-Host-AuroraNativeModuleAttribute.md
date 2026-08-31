# AuroraNativeModuleAttribute

兼容别名。新的宿主 Type 必须使用 [`AuroraNativeTypeAttribute`](API-Host-AuroraNativeTypeAttribute)。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

## 概述

不要用本特性声明 `Math`、`JSON`、`TDoc`、`console`、`HotPatch` 或应用 NativeType。

## 构造函数

```csharp
AuroraNativeModuleAttribute(string globalName)
```

## 属性

- `string GlobalName`
- `bool Writable`
- `bool Enumerable`

## 参见

- [AuroraNativeTypeAttribute](API-Host-AuroraNativeTypeAttribute)
