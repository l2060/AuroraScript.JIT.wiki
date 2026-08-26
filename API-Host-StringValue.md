# StringValue

不可变的脚本字符串包装器。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

不可变的脚本字符串包装器。

## 快速参考

`StringValue` 的最小用法。

```csharp
var text = StringValue.Of("Aurora");

Console.WriteLine(text.Value); // Aurora
```

## 构造函数

### `StringValue(string str)`

创建 `StringValue` 实例。

```csharp
StringValue(string str)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `str` | `string` | 是 | 初始字符串或字符。 |

**返回值**

新的 `StringValue` 实例。

### `StringValue(char str)`

创建 `StringValue` 实例。

```csharp
StringValue(char str)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `str` | `char` | 是 | 初始字符串或字符。 |

**返回值**

新的 `StringValue` 实例。

## 属性

### `Value`

```csharp
string Value
```

**参数**

无。

**返回值**

返回 `string`。

## 方法

### `Of`

```csharp
static StringValue Of(string value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `string` | 是 | 要包装或驻留的 CLR 字符串。 |

**返回值**

返回 `StringValue`。

### `Intern`

```csharp
static StringValue Intern(string value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `string` | 是 | 要包装或驻留的 CLR 字符串。 |

**返回值**

返回 `StringValue`。

### `IsTrue`

```csharp
bool IsTrue()
```

**参数**

无。

**返回值**

返回 `bool`。
