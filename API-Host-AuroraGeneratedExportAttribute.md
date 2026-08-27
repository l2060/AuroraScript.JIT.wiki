# AuroraGeneratedExportAttribute

一个可直调 Core 方法的程序集目录元数据。宿主代码不应直接应用此特性。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)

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
