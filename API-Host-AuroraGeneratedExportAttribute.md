# AuroraGeneratedExportAttribute

一个可直调 Core 方法的程序集目录元数据。宿主代码不应直接应用此特性。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [脚本原生类型](Script-Native-Types)

## 构造函数

```csharp
AuroraGeneratedExportAttribute(
    string globalName,
    string memberName,
    Type declaringType,
    string methodName,
    AuroraExportValueKind returnKind,
    AuroraExportValueKind[] parameterKinds,
    bool takesContext = false,
    bool takesThisObject = false)
```

## 属性

- `bool UseDynamicForExtraArguments` — 参数多于固定 Core 签名时，要求调用保留在动态适配器路径。该属性由生成器写入，宿主代码不应手动设置。
