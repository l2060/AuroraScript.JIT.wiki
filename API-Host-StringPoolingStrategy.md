# StringPoolingStrategy

控制 CLR 字符串如何包装为运行时 `StringValue` 对象。

命名空间：`AuroraScript`。种类：enum。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

控制 CLR 字符串如何包装为运行时 `StringValue` 对象。

## 值

### `StringPoolingStrategy.None`

始终创建新的 `StringValue` 包装器。

```csharp
var value = StringPoolingStrategy.None;
```

### `StringPoolingStrategy.Intern`

使用带弱引用的运行时字符串池以复用包装器。

```csharp
var value = StringPoolingStrategy.Intern;
```
