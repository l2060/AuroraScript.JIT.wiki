# ScriptDatum

表示 host 边界处的带标签 AuroraScript 值。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

主要的 host 可见运行时值。使用工厂方法或 `ClrMarshaller` 创建值，使用 `Kind`/`TryGet` 辅助方法检查值。

## 快速参考

```csharp
var datum = ScriptDatum.FromNumber(42);
if (datum.Kind == ValueKind.Number)
{
    Console.WriteLine(datum.Number);
}
```

## 属性

### `Null`

脚本 null 值。

```csharp
static readonly ScriptDatum Null
```

**参数**

无。

**返回值**

返回 `ScriptDatum`。

### `NaN`

脚本非数字（NaN）值。

```csharp
static readonly ScriptDatum NaN
```

**参数**

无。

**返回值**

返回 `ScriptDatum`。

### `True`

脚本 true 值。

```csharp
static readonly ScriptDatum True
```

**参数**

无。

**返回值**

返回 `ScriptDatum`。

### `False`

脚本 false 值。

```csharp
static readonly ScriptDatum False
```

**参数**

无。

**返回值**

返回 `ScriptDatum`。

### `Kind`

标识有效载荷的标签。

```csharp
ValueKind Kind
```

**参数**

无。

**返回值**

返回 `ValueKind`。

### `Number`

数值载荷；当 `Kind` 为 `Number` 时检查此属性。

```csharp
double Number
```

**参数**

无。

**返回值**

返回 `double`。

### `Boolean`

布尔载荷；当 `Kind` 为 `Boolean` 时检查此属性。

```csharp
bool Boolean
```

**参数**

无。

**返回值**

返回 `bool`。

### `Object`

对象支持类型的对象载荷。

```csharp
ScriptObject Object
```

**参数**

无。

**返回值**

返回 `ScriptObject`。

### `String`

字符串载荷；当 `Kind` 为 `String` 时检查此属性。

```csharp
StringValue String
```

**参数**

无。

**返回值**

返回 `StringValue`。

## 方法

### `FromBoolean`

创建包含布尔值的 datum。

```csharp
static ScriptDatum FromBoolean(bool value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `bool` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromNumber`

创建包含数字的 datum。

```csharp
static ScriptDatum FromNumber(double value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `double` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromString`

创建包含字符串的 datum。

```csharp
static ScriptDatum FromString(string value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `string` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromString`

创建包含字符串的 datum。

```csharp
static ScriptDatum FromString(StringValue value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `StringValue` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromArray`

创建包含脚本数组的 datum。

```csharp
static ScriptDatum FromArray(ScriptArray value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ScriptArray` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromDate`

创建包含日期的 datum。

```csharp
static ScriptDatum FromDate(DateTime date)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `date` | `DateTime` | 是 | 要包装的源日期。 |

**返回值**

返回 `ScriptDatum`。

### `FromDate`

创建包含日期的 datum。

```csharp
static ScriptDatum FromDate(DateTimeOffset date)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `date` | `DateTimeOffset` | 是 | 要包装的源日期。 |

**返回值**

返回 `ScriptDatum`。

### `FromRegex`

创建包含正则表达式的 datum。

```csharp
static ScriptDatum FromRegex(ScriptRegex value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ScriptRegex` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromObject`

创建包含脚本对象的 datum。

```csharp
static ScriptDatum FromObject(ScriptObject value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ScriptObject` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromError`

创建包含脚本错误的 datum。

```csharp
static ScriptDatum FromError(ScriptError value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ScriptError` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromBonding`

创建包含原始 host 回调的 datum。

```csharp
static ScriptDatum FromBonding(ClrDatumDelegate value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ClrDatumDelegate` | 是 | 要包装的源值。 |

**返回值**

返回 `ScriptDatum`。

### `ToObject`

返回 datum 的对象表示。

```csharp
static ScriptObject ToObject(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `ScriptObject`。

### `IsTrue`

测试脚本真值性。

```csharp
static bool IsTrue(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `bool`。

### `IsFalse`

测试脚本假值性。

```csharp
static bool IsFalse(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `bool`。

### `GetTypeName`

返回运行时类型名称。

```csharp
static string GetTypeName(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `string`。

### `TypeOf`

返回脚本 `typeof` 结果。

```csharp
static ScriptDatum TypeOf(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `ScriptDatum`。

### `ToString`

返回脚本字符串表示。

```csharp
static string ToString(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `string`。

### `TryToNumber`

尝试数值转换，转换失败时不抛出异常。

```csharp
static bool TryToNumber(in ScriptDatum d, out double value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out double` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryToInteger`

尝试整数转换，转换失败时不抛出异常。

```csharp
static bool TryToInteger(in ScriptDatum d, out long value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out long` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetAnyObject`

尝试读取任意对象支持的载荷。

```csharp
static bool TryGetAnyObject(in ScriptDatum d, out ScriptObject value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptObject` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetObject`

尝试读取对象载荷。

```csharp
static bool TryGetObject(in ScriptDatum d, out ScriptObject value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptObject` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetArray`

尝试读取数组载荷。

```csharp
static bool TryGetArray(in ScriptDatum d, out ScriptArray value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptArray` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetString`

尝试读取字符串载荷。

```csharp
static bool TryGetString(in ScriptDatum d, out StringValue value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out StringValue` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetDate`

尝试读取日期载荷。

```csharp
static bool TryGetDate(in ScriptDatum d, out ScriptDate value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptDate` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetRegex`

尝试读取正则表达式载荷。

```csharp
static bool TryGetRegex(in ScriptDatum d, out ScriptRegex value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptRegex` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetFunction`

尝试读取闭包载荷。

```csharp
static bool TryGetFunction(in ScriptDatum d, out ClosureFunction value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ClosureFunction` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetError`

尝试读取错误载荷。

```csharp
static bool TryGetError(in ScriptDatum d, out ScriptError value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptError` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `Clone`

克隆 datum；可选地深克隆对象支持的内容。

```csharp
static ScriptDatum Clone(in ScriptDatum d, bool deepth = false)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `deepth` | `bool` | 否 | `true` 表示请求深克隆；否则执行默认克隆。 |

**返回值**

返回 `ScriptDatum`。

## 转换

### `bool to ScriptDatum`

将 `bool` 值隐式转换为 `ScriptDatum`。

```text
bool -> ScriptDatum
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| source | `bool` | 是 | 要转换的 CLR 值。 |

**返回值**

返回 `ScriptDatum`。

### `string to ScriptDatum`

将 `string` 值隐式转换为 `ScriptDatum`。

```text
string -> ScriptDatum
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| source | `string` | 是 | 要转换的 CLR 值。 |

**返回值**

返回 `ScriptDatum`。

### `int/long/float/double and related numeric types to ScriptDatum`

将 `int/long/float/double and related numeric types` 值隐式转换为 `ScriptDatum`。

```text
int/long/float/double and related numeric types -> ScriptDatum
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| source | `int/long/float/double and related numeric types` | 是 | 要转换的 CLR 值。 |

**返回值**

返回 `ScriptDatum`。
