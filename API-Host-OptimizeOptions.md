# OptimizeOptions

控制调试友好或优化代码生成。

命名空间：`AuroraScript`。种类：enum。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

控制调试友好或优化代码生成。

## 值

### `OptimizeOptions.Debug`

禁用内联和 JIT 优化；配合 Persistence 时支持完整调试符号。

```csharp
var value = OptimizeOptions.Debug;
```

### `OptimizeOptions.Release`

启用内联和 JIT 优化以获得更高运行时性能。

```csharp
var value = OptimizeOptions.Release;
```
