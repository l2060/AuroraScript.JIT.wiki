# NumberValue

不可变的脚本数字包装器。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

不可变的脚本数字包装器。

## 快速参考

`NumberValue` 的最小用法。

```csharp
var count = NumberValue.Of(42);

Console.WriteLine(count.Int32Value); // 42
```

## 构造函数

### `NumberValue(double dValue = 0)`

创建 `NumberValue` 实例。

```csharp
NumberValue(double dValue = 0)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `dValue` | `double` | 否 | 初始数值。 |

**返回值**

新的 `NumberValue` 实例。

## 属性

### `DoubleValue`

```csharp
double DoubleValue
```

**参数**

无。

**返回值**

返回 `double`。

### `Int32Value`

```csharp
int Int32Value
```

**参数**

无。

**返回值**

返回 `int`。

### `Int64Value`

```csharp
long Int64Value
```

**参数**

无。

**返回值**

返回 `long`。

## 方法

### `Of`

```csharp
static NumberValue Of(double value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `double` | 是 | 要包装的数值。 |

**返回值**

返回 `NumberValue`。
