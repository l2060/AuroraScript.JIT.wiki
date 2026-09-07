# NativePackageAttribute

把仅含静态成员的 `[NativeType]` 标为可选导入包。该类型不会注册到脚本全局。

命名空间：`AuroraScript.Hosting`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [NativePackages](API-Host-NativePackages)

## 构造函数

```csharp
NativePackageAttribute(string importPath)
```

`importPath` 是脚本使用的裸导入路径，例如 `fs`。

用 `EngineOptions.WithPackages` 启用，不要列入 `WithNativeTypes`。
