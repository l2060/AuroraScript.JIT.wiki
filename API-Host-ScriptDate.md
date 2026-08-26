# ScriptDate

基于 `DateTimeOffset` 的脚本日期包装器。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

基于 `DateTimeOffset` 的脚本日期包装器。

## 快速参考

`ScriptDate` 的最小用法。

```csharp
var date = new ScriptDate(
    new DateTimeOffset(2026, 8, 19, 0, 0, 0, TimeSpan.Zero));

Console.WriteLine(date.Format("yyyy-MM-dd")); // 2026-08-19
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

### `Format`

```csharp
string Format(string format = null)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `format` | `string` | 否 | 签名所需的 `string` 参数。 |

**返回值**

返回 `string`。
