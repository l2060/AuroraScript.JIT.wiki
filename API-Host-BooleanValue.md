# BooleanValue

不可变的脚本布尔值包装器。

命名空间：`AuroraScript.Runtime.Types`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`BooleanValue` 是脚本布尔值的运行时对象形式。由于该类型不可变，两个规范实例 `True` 和 `False` 会被复用；`Of` 返回其中之一而非分配新对象。

> [!TIP]
> 当 API 已接受 [ScriptDatum](API-Host-ScriptDatum) 时，优先使用 `ScriptDatum.True`、`ScriptDatum.False` 或 `ScriptDatum.FromBoolean`，完全避免对象包装器。

## 快速参考

`BooleanValue` 的最小用法。

```csharp
var enabled = BooleanValue.Of(true);

Console.WriteLine(enabled.Value); // True
```

## 字段

### `True`

```csharp
static readonly BooleanValue True
```

规范的脚本 `true` 实例。

**参数**

无。

**返回值**

返回 `BooleanValue`。

```csharp
var current = BooleanValue.True;
```

### `False`

```csharp
static readonly BooleanValue False
```

规范的脚本 `false` 实例。

**参数**

无。

**返回值**

返回 `BooleanValue`。

```csharp
var current = BooleanValue.False;
```

### `Value`

```csharp
bool Value
```

底层 CLR 布尔值。

**参数**

无。

**返回值**

返回 `bool`。

```csharp
Console.WriteLine(enabled.Value); // True
```

### `IntValue`

```csharp
int IntValue
```

布尔值的数值投影。

**参数**

无。

**返回值**

返回 `int`。

```csharp
Console.WriteLine(enabled.IntValue);
```

### `StrValue`

```csharp
StringValue StrValue
```

布尔值的字符串投影。

**参数**

无。

**返回值**

返回 `StringValue`。

```csharp
Console.WriteLine(enabled.StrValue);
```

## 方法

### `Of`

```csharp
static BooleanValue Of(bool value)
```

返回 CLR 布尔值对应的规范实例。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `bool` | 是 | 要包装的值。 |

**返回值**

返回 `BooleanValue`。

**行为**

`Of` 返回 `True` 或 `False`，因此结果可以通过引用比较。

```csharp
var enabled = BooleanValue.Of(true);
```
