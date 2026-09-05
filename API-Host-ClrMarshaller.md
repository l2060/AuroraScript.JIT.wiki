# ClrMarshaller

CLR 值与 AuroraScript 运行时值之间的值转换辅助类。

命名空间：`AuroraScript.Runtime.Interop`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClrMarshaller` 提供显式的边界转换。当 API 已接受 [ScriptDatum](API-Host-ScriptDatum) 时，直接传递 datum 以避免不必要的对象包装和反向转换。

> [!TIP]
> 对普通宿主值使用 `ToDatum` 和 `ToScript`；需要精确 64 位整数时使用 `ScriptDatum.FromInt64` / `FromUInt64`。CLR `long` / `ulong` 以及以它们为底层类型的枚举会封送为 `int64` / `uint64`。

## 快速参考

`ClrMarshaller` 的最小用法。

```csharp
var arguments = ClrMarshaller.ToDatums(new object[] { 20, 22 });
var result = domain.Execute("MAIN", "add", arguments);
```

## 方法

### `ToDatum`

```csharp
static ScriptDatum ToDatum(object value)
```

将 CLR 值转换为运行时值。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `object` | 是 | 要转换的 CLR 值。 |

**返回值**

返回 `ScriptDatum`。

```csharp
var datum = ClrMarshaller.ToDatum(new[] { 1, 2, 3 });
```

### `WriteToDatum`

```csharp
static void WriteToDatum(ref ScriptDatum datum, object value)
```

将转换后的 CLR 值写入现有 datum 槽。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `datum` | `ref ScriptDatum` | 是 | 接收转换值的槽。 |
| `value` | `object` | 是 | 要转换的 CLR 值。 |

**返回值**

无。

**行为**

在原始 [ClrDatumDelegate](API-Host-ClrDatumDelegate) 回调中优先使用此重载，其中结果槽已通过引用可用。

```csharp
var datum = ClrMarshaller.ToDatum(new[] { 1, 2, 3 });
ClrMarshaller.WriteToDatum(ref datum, "Aurora");
```

### `ToDatums`

```csharp
static ScriptDatum[] ToDatums(object[] values)
static ScriptDatum[] ToDatums(ScriptObject[] arguments)
```

将参数数组转换为运行时值。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `values` | `object[]` | 是 | 要转换的 CLR 值。第一个重载使用。 |
| `arguments` | `ScriptObject[]` | 是 | 要转换的脚本对象。第二个重载使用。 |

**返回值**

返回 `ScriptDatum[]`。

```csharp
var arguments = ClrMarshaller.ToDatums(new object[] { 20, 22 });
var result = domain.Execute("MAIN", "add", arguments);
```

### `ToScript`

```csharp
static ScriptObject ToScript(object value)
```

将 CLR 值转换为脚本对象。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `value` | `object` | 是 | 要转换的 CLR 值。 |

**返回值**

返回脚本可用的 `ScriptObject`。

```csharp
var scriptValue = ClrMarshaller.ToScript(new { Name = "Aurora" });
```

### `TryConvertArgument`

```csharp
static bool TryConvertArgument(ScriptObject scriptValue, Type targetType, out object result)
static bool TryConvertArgument(in ScriptDatum datum, Type targetType, out object result)
```

尝试将脚本值转换为请求的 CLR 类型。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `scriptValue` | `ScriptObject` | 是 | 要转换的脚本对象。第一个重载使用。 |
| `datum` | `in ScriptDatum` | 是 | 要转换的运行时值。第二个重载使用。 |
| `targetType` | `Type` | 是 | 请求的 CLR 类型。 |
| `result` | `out object` | 是 | 接收转换结果。 |

**返回值**

转换成功时返回 `true`；否则返回 `false`。

**行为**

该方法通过返回值报告失败而非抛出异常，因此宿主决定如何处理不兼容的脚本值。

```csharp
var value = ScriptDatum.FromNumber(42);
if (ClrMarshaller.TryConvertArgument(value, typeof(int), out var result))
{
    Console.WriteLine((int)result);
}
```
