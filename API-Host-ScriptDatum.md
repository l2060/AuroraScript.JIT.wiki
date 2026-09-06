# ScriptDatum

表示宿主边界处的带标签 AuroraScript 值。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

主要的宿主可见运行时值。使用工厂或 ClrMarshaller 创建值，使用 Kind/TryGet 辅助方法检查值。`Kind` 是存储标签；`TypeOf` / `GetTypeName` 与脚本 `typeof` 运算符一致，当 `Kind` 为 `Object` 时包括 `"Int8Array"` 和 `"StringBuffer"` 等构造函数名称。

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

标识当前有效负载的存储标签。打包数组及其他原生对象保持为 `Object`；使用 `TypeOf` 获取脚本类型名称。

```csharp
ValueKind Kind
```

**参数**

无。

**返回值**

返回 `ValueKind`。

### `Number`

数值负载；当 `Kind` 为 `Number` 时检查。

```csharp
double Number
```

**参数**

无。

**返回值**

返回 `double`。

### `Boolean`

布尔负载；当 `Kind` 为 `Boolean` 时检查。

```csharp
bool Boolean
```

**参数**

无。

**返回值**

返回 `bool`。

### `Object`

面向对象类型 kind 的对象负载。

```csharp
ScriptObject Object
```

**参数**

无。

**返回值**

返回 `ScriptObject`。

### `String`

字符串负载；当 `Kind` 为 `String` 时检查。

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

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `bool` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromNumber`

创建包含数值的 datum。

```csharp
static ScriptDatum FromNumber(double value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `double` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromInt64`

创建包含精确有符号 64 位整数的 datum。`Kind` 为 `ValueKind.Int64`。

```csharp
static ScriptDatum FromInt64(long value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `long` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromUInt64`

创建包含精确无符号 64 位整数的 datum。`Kind` 为 `ValueKind.UInt64`。

```csharp
static ScriptDatum FromUInt64(ulong value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ulong` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromString`

创建包含字符串的 datum。

```csharp
static ScriptDatum FromString(string value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `string` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromString`

创建包含字符串的 datum。

```csharp
static ScriptDatum FromString(StringValue value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `StringValue` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromArray`

创建包含脚本数组的 datum。

```csharp
static ScriptDatum FromArray(ScriptArray value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ScriptArray` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromDate`

创建包含日期的 datum。

```csharp
static ScriptDatum FromDate(DateTime date)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `date` | `DateTime` | 是 | 要包装的来源日期。 |

**返回值**

返回 `ScriptDatum`。

### `FromDate`

创建包含日期的 datum。

```csharp
static ScriptDatum FromDate(DateTimeOffset date)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `date` | `DateTimeOffset` | 是 | 要包装的来源日期。 |

**返回值**

返回 `ScriptDatum`。

### `FromRegex`

创建包含正则表达式的 datum。

```csharp
static ScriptDatum FromRegex(ScriptRegex value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ScriptRegex` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromObject`

创建包含脚本对象的 datum。

```csharp
static ScriptDatum FromObject(ScriptObject value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ScriptObject` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromError`

创建包含脚本错误的 datum。

```csharp
static ScriptDatum FromError(ScriptError value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ScriptError` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromBonding`

创建包含原始宿主回调的 datum。

```csharp
static ScriptDatum FromBonding(ClrDatumDelegate value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `ClrDatumDelegate` | 是 | 要包装的来源值。 |

**返回值**

返回 `ScriptDatum`。

### `FromBondingGetter`

创建包含原生属性 getter 的 datum。

```csharp
static ScriptDatum FromBondingGetter(ClrGetterDelegate callback)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `callback` | `ClrGetterDelegate` | 是 | 每次读取属性时调用的 getter。 |

**返回值**

返回包装 getter 的 `ScriptDatum`。

### `FromBondingAccessor`

创建包含原生属性 getter/setter 的 datum。getter 或 setter 可以为 `null`，用于只写或只读属性。

```csharp
static ScriptDatum FromBondingAccessor(
    ClrGetterDelegate getter,
    ClrSetterDelegate setter)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `getter` | `ClrGetterDelegate` | 否 | 属性读取回调。 |
| `setter` | `ClrSetterDelegate` | 否 | 属性写入回调。 |

**返回值**

返回包装访问器的 `ScriptDatum`。

### `ToObject`

返回 datum 的对象表示。

```csharp
static ScriptObject ToObject(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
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

| 名称 | 类型 | 必需 | 说明 |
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

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `bool`。

### `GetTypeName`

返回脚本 `typeof` 字符串，包括以 `ValueKind.Object` 存储的原生对象的构造函数名称。

```csharp
static string GetTypeName(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `string`。

### `TypeOf`

返回内联的脚本 `typeof` 名称，作为字符串 datum。`Int8Array` 等原生对象报告其构造函数名称，而非 `"object"`。

```csharp
static ScriptDatum TypeOf(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `ScriptDatum` | 是 | 要检查或转换的 datum。 |

**返回值**

返回 `ScriptDatum`。

### `ToString`

返回脚本的字符串表示。

```csharp
static string ToString(ScriptDatum d)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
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

| 名称 | 类型 | 必需 | 说明 |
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

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out long` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetAnyObject`

尝试读取任意基于对象的负载。

```csharp
static bool TryGetAnyObject(in ScriptDatum d, out ScriptObject value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptObject` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetScriptObject`

尝试把任意脚本值物化为 `ScriptObject`：null/boolean/number/string 会装箱为不可变包装器，其余 kind 返回已有对象引用。生成的宿主导出适配器在对象参数上使用此辅助方法。

```csharp
static bool TryGetScriptObject(in ScriptDatum value, out ScriptObject result)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `result` | `out ScriptObject` | 是 | 方法返回 `true` 时接收对象。 |

**返回值**

返回 `bool`。

### `TryGetObject`

尝试读取对象负载。

```csharp
static bool TryGetObject(in ScriptDatum d, out ScriptObject value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptObject` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetArray`

尝试读取数组负载。

```csharp
static bool TryGetArray(in ScriptDatum d, out ScriptArray value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptArray` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetString`

尝试读取字符串负载。

```csharp
static bool TryGetString(in ScriptDatum d, out StringValue value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out StringValue` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetDate`

尝试读取日期负载。

```csharp
static bool TryGetDate(in ScriptDatum d, out ScriptDate value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptDate` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetRegex`

尝试读取正则表达式负载。

```csharp
static bool TryGetRegex(in ScriptDatum d, out ScriptRegex value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptRegex` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetFunction`

尝试读取闭包负载。

```csharp
static bool TryGetFunction(in ScriptDatum d, out ClosureFunction value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ClosureFunction` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `TryGetError`

尝试读取错误负载。

```csharp
static bool TryGetError(in ScriptDatum d, out ScriptError value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `value` | `out ScriptError` | 是 | 方法返回 `true` 时接收转换或提取的值。 |

**返回值**

返回 `bool`。

### `Clone`

克隆 datum；可选深克隆基于对象的内容。

```csharp
static ScriptDatum Clone(in ScriptDatum d, bool deepth = false)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `d` | `in ScriptDatum` | 是 | 要检查或转换的 datum。 |
| `deepth` | `bool` | 否 | `true` 请求深克隆；否则执行默认克隆。 |

**返回值**

返回 `ScriptDatum`。

## 转换

### `bool to ScriptDatum`

将 `bool` 值隐式转换为 `ScriptDatum`。

```text
bool -> ScriptDatum
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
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

| 名称 | 类型 | 必需 | 说明 |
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

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| source | `int/long/float/double and related numeric types` | 是 | 要转换的 CLR 值。 |

**返回值**

返回 `ScriptDatum`。
