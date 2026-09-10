# ScriptDate

基于 `DateTimeOffset` 的脚本日期包装器。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

基于 `DateTimeOffset` 的脚本日期包装器。

`Year`、`Month`、`Day`、`Hour`、`Minute`、`Second`、`Millisecond`、`DayOfYear` 的 `get` 访问器直接标注 `[Export(..., IsGetter = true)]`，对应 `*Core()` 转发方法已移除。已证明类型的脚本读取直接调用 CLR getter；动态读取保留现有适配器和冻结原型，脚本返回值仍为 Number。

`DayOfWeekCore()` 和 `TicksCore()` 保留，负责枚举及整数到脚本 Number 的转换。CLR 调用方继续使用 `DayOfWeek`、`Ticks` 属性。

## 快速参考

`ScriptDate` 的最小用法。

```csharp
var date = new ScriptDate(
    new DateTimeOffset(2026, 8, 19, 0, 0, 0, TimeSpan.Zero));

Console.WriteLine(date.FormatCore("yyyy-MM-dd")); // 2026-08-19
```

## 构造函数

### `ScriptDate(DateTime date)`

创建 `ScriptDate` 实例。

```csharp
ScriptDate(DateTime date)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `date` | `DateTime` | 是 | 要包装的日期值。 |

**返回值**

新的 `ScriptDate` 实例。

### `ScriptDate(DateTimeOffset dateTimeOffset)`

创建 `ScriptDate` 实例。

```csharp
ScriptDate(DateTimeOffset dateTimeOffset)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `dateTimeOffset` | `DateTimeOffset` | 是 | 要包装的日期与偏移量。 |

**返回值**

新的 `ScriptDate` 实例。

### `ScriptDate(long ticks)`

创建 `ScriptDate` 实例。

```csharp
ScriptDate(long ticks)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `ticks` | `long` | 是 | 要包装的日期 ticks。 |

**返回值**

新的 `ScriptDate` 实例。

## 属性

### `DateTime`

```csharp
DateTimeOffset DateTime
```

**参数**

无。

**返回值**

返回 `DateTimeOffset`。

### `Year`

日历年。

```csharp
int Year
```

**参数**

无。

**返回值**

返回 `int`。

### `Month`

日历月。

```csharp
int Month
```

**参数**

无。

**返回值**

返回 `int`。

### `Day`

日（月内）。

```csharp
int Day
```

**参数**

无。

**返回值**

返回 `int`。

### `Hour`

小时分量。

```csharp
int Hour
```

**参数**

无。

**返回值**

返回 `int`。

### `Minute`

分钟分量。

```csharp
int Minute
```

**参数**

无。

**返回值**

返回 `int`。

### `Second`

秒分量。

```csharp
int Second
```

**参数**

无。

**返回值**

返回 `int`。

### `Millisecond`

毫秒分量。

```csharp
int Millisecond
```

**参数**

无。

**返回值**

返回 `int`。

### `DayOfWeek`

星期几。

```csharp
DayOfWeek DayOfWeek
```

**参数**

无。

**返回值**

返回 `DayOfWeek`。

### `DayOfYear`

年内第几天（从 1 开始）。

```csharp
int DayOfYear
```

**参数**

无。

**返回值**

返回 `int`。

### `Ticks`

底层日期 ticks。

```csharp
long Ticks
```

**参数**

无。

**返回值**

返回 `long`。

## 方法

### `FormatCore`

```csharp
string FormatCore(string format = null)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `format` | `string` | 否 | CLR 日期格式；此辅助方法没有引擎上下文。 |

**返回值**

返回 `string`。

### `ToStringCore`

```csharp
string ToStringCore(ScriptContext ctx, string format = null)
```

脚本 `date.toString` 的导出入口。省略格式时读取 `ctx.Engine.Options.Runtime.DateTimeFormat`；直调和动态调用统一使用调用时的引擎配置。显式脚本 `null` 沿用原有字符串转换，得到格式字符串 `"null"`。

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `ctx` | `ScriptContext` | 是 | 当前调用上下文，由脚本运行时传入。 |
| `format` | `string` | 否 | CLR 格式；为 CLR `null` 时使用引擎格式。 |

返回格式化后的 `string`。
