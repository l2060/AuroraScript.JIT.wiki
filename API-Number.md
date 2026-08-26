# Number

数值转换、数值边界常量以及解析辅助方法。

[脚本 API 参考](API-Script-Reference)

## 概述

`Number` 将值转换为 AuroraScript 数值，并提供数值边界常量以及数值检查与解析器。无法转换的输入会产生 `NaN`。

`Number` 可调用，因此 `Number(value)` 可直接转换值，且始终产生原始数值而非包装对象。

> [!IMPORTANT]
> `NaN` 不等于自身，因此 `value == Number.NaN` 永远不会为 `true`。请使用 `Number.isNaN(value)` 进行测试。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `Number([value])` | `number` | 将值转换为数值。 |
| `Number.MAX_VALUE` | `number` | 最大有限数。 |
| `Number.MIN_VALUE` | `number` | 最小正数。 |
| `Number.MAX_SAFE_INTEGER` | `number` | 可安全表示的最大整数。 |
| `Number.MIN_SAFE_INTEGER` | `number` | 可安全表示的最小整数。 |
| `Number.NaN` | `number` | 非数字（NaN）常量。 |
| `Number.POSITIVE_INFINITY` | `number` | 正无穷。 |
| `Number.NEGATIVE_INFINITY` | `number` | 负无穷。 |
| `Number.isNaN(value)` | `boolean` | 报告值是否为 `NaN`。 |
| `Number.isInteger(value)` | `boolean` | 报告值是否为整数。 |
| `Number.isInfinity(value)` | `boolean` | 报告值是否为无穷。 |
| `Number.parseFloat(value)` | `number` | 解析浮点数。 |
| `Number.parseInt(value)` | `number` | 解析整数。 |
| `number.toString([radix])` | `string` | 将数值格式化为文本。 |

## 构造函数

### `Number([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 否 | 要转换的值。 |

**返回值**

`number` — 转换后的数值；转换失败时为 `NaN`。

**示例**

```javascript
return Number("42"); // 42
```

## 常量

所有 `Number` 常量均为只读数值。

| 常量 | Type | 说明 |
| --- | --- | --- |
| `Number.MAX_VALUE` | `number` | 运行时能表示的最大有限数。 |
| `Number.MIN_VALUE` | `number` | 运行时能表示的最小正数。 |
| `Number.MAX_SAFE_INTEGER` | `number` | 可精确表示的最大整数。 |
| `Number.MIN_SAFE_INTEGER` | `number` | 可精确表示的最小整数。 |
| `Number.NaN` | `number` | 非数字（NaN）常量。 |
| `Number.POSITIVE_INFINITY` | `number` | 正无穷。 |
| `Number.NEGATIVE_INFINITY` | `number` | 负无穷。 |

**示例**

```javascript
var withinSafeRange = Number.MAX_SAFE_INTEGER > 0 && Number.MIN_SAFE_INTEGER < 0;
var bounded = Number.NEGATIVE_INFINITY < Number.MIN_VALUE && Number.MAX_VALUE < Number.POSITIVE_INFINITY;
return withinSafeRange && bounded && Number.isNaN(Number.NaN); // true
```

## 方法

### `Number.isNaN(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 要检查的值。 |

**返回值**

`boolean` — 值是否为 `NaN`。

**示例**

```javascript
return Number.isNaN(Number("not a number")); // true
```

### `Number.isInteger(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 要检查的值。 |

**返回值**

`boolean` — 值是否为整数。

**示例**

```javascript
return Number.isInteger(42); // true
```

### `Number.isInfinity(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 要检查的值。 |

**返回值**

`boolean` — 值是否为正无穷或负无穷。

**示例**

```javascript
return Number.isInfinity(Number.POSITIVE_INFINITY); // true
```

### `Number.parseFloat(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` or `number` | 是 | 要解析的文本或数值。 |

**返回值**

`number` — 解析后的浮点值；解析失败时为 `NaN`。

**示例**

```javascript
return Number.parseFloat("3.14"); // 3.14
```

### `Number.parseInt(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` or `number` | 是 | 要解析的文本或数值。 |

**返回值**

`number` — 解析后的整数；解析失败时为 `NaN`。

**示例**

```javascript
return Number.parseInt("42"); // 42
```

### `number.toString([radix])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `radix` | `number` | 否 | 格式化数值所用的进制。 |

**返回值**

`string` — 格式化后的数值。

**示例**

```javascript
return (42).toString(); // "42"
```
