# NullValue

脚本 null 单例对象。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

脚本 null 单例对象。

## 快速参考

`NullValue` 的最小用法。

```csharp
var missing = NullValue.Instance;

Console.WriteLine(ReferenceEquals(missing, NullValue.Instance)); // True
```

## 属性

### `Instance`

```csharp
static readonly NullValue Instance
```

**参数**

无。

**返回值**

返回 `NullValue`。

```csharp
var nullObject = NullValue.Instance;
```
