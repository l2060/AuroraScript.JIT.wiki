# Date

带分量访问器与格式化功能的日期时间值。

[脚本 API 参考](API-Script-Reference)

## 概述

`Date` 包装 .NET 日期/时间值。可从 tick 计数或受支持的格式化日期字符串创建日期，所有分量属性均为只读。

字符串解析与文化无关。若已配置宿主 `Runtime.DateTimeFormat` 则优先尝试，随后尝试内置不变格式：

- `yyyy-MM-dd`
- `yyyy-MM-dd HH:mm:ss`
- `yyyy-MM-dd HH:mm:ss.fff`
- `yyyy-MM-dd HH:mm:ss fff`
- `yyyy-MM-ddTHH:mm:ss.fff`

> [!NOTE]
> 构造函数不读取系统时钟。当前本地时间请用 `Date.now()`，当前 UTC 时间请用 `Date.utcNow()`。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new Date(value)` | `date` | 从 tick 或受支持的日期字符串创建日期。 |
| `Date.now()` | `date` | 当前本地时间戳。 |
| `Date.utcNow()` | `date` | 当前 UTC 时间戳。 |
| `Date.parse(value)` | `date` | 解析日期/时间字符串或 tick 值。 |
| `date.year` | `number` | 年份分量。 |
| `date.month` | `number` | 月份分量，`1` 至 `12`。 |
| `date.day` | `number` | 日（月内）分量。 |
| `date.hour` | `number` | 小时分量。 |
| `date.minute` | `number` | 分钟分量。 |
| `date.second` | `number` | 秒分量。 |
| `date.millisecond` | `number` | 毫秒分量。 |
| `date.dayOfWeek` | `number` | 星期分量。 |
| `date.dayOfYear` | `number` | 年内日序分量。 |
| `date.ticks` | `number` | 底层 tick 值。 |
| `date.toString([format])` | `string` | 将日期格式化为文本。 |

## 构造函数

### `new Date(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` or `string` | 是 | tick 计数，或受支持格式的日期文本。 |

**返回值**

`date` — 解析后的日期值。

**行为**

优先尝试宿主 `Runtime.DateTimeFormat`，随后尝试概述中列出的内置不变格式。

**示例**

```javascript
var date = new Date("2026-08-19");
return date.year; // 2026
```

## 属性

所有 `Date` 分量属性均为只读数值。

| 属性 | Type | 说明 |
| --- | --- | --- |
| `date.year` | `number` | 年份分量。 |
| `date.month` | `number` | 月份分量，`1` 至 `12`。 |
| `date.day` | `number` | 日（月内）分量。 |
| `date.hour` | `number` | 小时分量。 |
| `date.minute` | `number` | 分钟分量。 |
| `date.second` | `number` | 秒分量。 |
| `date.millisecond` | `number` | 毫秒分量。 |
| `date.dayOfWeek` | `number` | 星期分量，为其枚举数值。 |
| `date.dayOfYear` | `number` | 年内日序分量。 |
| `date.ticks` | `number` | 底层 tick 值。 |

**示例**

```javascript
var date = new Date("2026-08-19 10:30:45.123");
return date.year + ":" + date.month + ":" + date.day + ":" + date.millisecond; // 2026:8:19:123
```

## 方法

### `Date.now()`

**参数**

无。

**返回值**

`date` — 当前本地时间戳。

**示例**

```javascript
return Date.now().year;
```

### `Date.utcNow()`

**参数**

无。

**返回值**

`date` — 当前 UTC 时间戳。

**示例**

```javascript
return Date.utcNow().year;
```

### `Date.parse(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` or `number` | 是 | 受支持格式的日期文本，或 tick 计数。 |

**返回值**

`date` — 解析后的日期值。

**行为**

优先尝试宿主 `Runtime.DateTimeFormat`，随后尝试内置不变格式。

> [!WARNING]
> 超出受支持格式的文本不是可靠输入。解析前请规范化传入的日期字符串。

**示例**

```javascript
return Date.parse("2026-08-19 10:30:00").hour; // 10
```

```javascript
var precise = Date.parse("1991-02-01 12:32:55 666");
return precise.millisecond; // 666
```

### `date.toString([format])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `format` | `string` | 否 | .NET 日期格式字符串。省略时使用宿主 `Runtime.DateTimeFormat`。 |

省略参数时，普通调用、类型已知的直调和动态调用均使用当前调用引擎的配置。显式传入脚本 `null` 保留原有字符串转换行为，格式字符串为 `"null"`。

**返回值**

`string` — 格式化后的日期文本。

**示例**

```javascript
var date = new Date("2026-08-19");
return date.toString("yyyy/MM/dd"); // "2026/08/19"
```
