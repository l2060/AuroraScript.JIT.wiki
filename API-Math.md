# Math

数学常量与数值函数。

[脚本 API 参考](API-Script-Reference)

## 概述

`Math` 是仅含数值运算的基础设施 NativeType。`typeof Math` 为 `"type"`，`new Math()` 失败，也不保存状态。三角函数以弧度为输入并返回弧度。引擎通过 [脚本原生类型](Script-Native-Types) 实现该全局：未遮蔽的常量读取使用 `ldsfld`；固定参数方法在类型已证明时可直调 Core；`max`/`min` 因 `params` 走 Datum 适配器。

> [!CAUTION]
> `Math.random` 返回伪随机值。切勿将其用于安全令牌、会话标识符或任何加密用途。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `Math.PI` | `number` | 圆周率常量 pi。 |
| `Math.E` | `number` | 欧拉数。 |
| `Math.Tau` | `number` | 圆周率常量 tau，等于 `2 * PI`。 |
| `Math.DEG_PER_RAD` | `number` | 度/弧度转换因子。 |
| `Math.abs(value)` | `number` | 绝对值。 |
| `Math.max(...values)` | `number` | 最大参数。 |
| `Math.min(...values)` | `number` | 最小参数。 |
| `Math.random()` | `number` | 伪随机数。 |
| `Math.log(value)` | `number` | 自然对数。 |
| `Math.pow(x, y)` | `number` | `x` 的 `y` 次幂。 |
| `Math.exp(value)` | `number` | `e` 的 `value` 次幂。 |
| `Math.cos(value)` | `number` | 弧度角余弦。 |
| `Math.sin(value)` | `number` | 弧度角正弦。 |
| `Math.tan(value)` | `number` | 弧度角正切。 |
| `Math.acos(value)` | `number` | 反余弦（弧度）。 |
| `Math.asin(value)` | `number` | 反正弦（弧度）。 |
| `Math.atan(value)` | `number` | 反正切（弧度）。 |
| `Math.ceil(value)` | `number` | 向上取整到最近整数。 |
| `Math.floor(value)` | `number` | 向下取整到最近整数。 |
| `Math.round(value)` | `number` | 四舍五入到最近整数。 |

## 常量

| 常量 | Type | 说明 |
| --- | --- | --- |
| `Math.PI` | `number` | 圆周率常量 pi。 |
| `Math.E` | `number` | 欧拉数。 |
| `Math.Tau` | `number` | 圆周率常量 tau，等于 `2 * PI`。 |
| `Math.DEG_PER_RAD` | `number` | 每弧度对应的度数，用于将弧度转换为度。 |

**示例**

```javascript
var halfTurn = Math.PI * Math.DEG_PER_RAD;
var fullTurn = Math.Tau * Math.DEG_PER_RAD;
return Math.round(halfTurn) + ":" + Math.round(fullTurn) + ":" + Math.round(Math.E); // 180:360:3
```

## 方法

### `Math.abs(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 绝对值。

**示例**

```javascript
return Math.abs(-4); // 4
```

### `Math.max(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `number` | 是 | 一个或多个数值，以可变参数形式传入。 |

**返回值**

`number` — 最大参数。

**示例**

```javascript
return Math.max(2, 8, 5); // 8
```

### `Math.min(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `number` | 是 | 一个或多个数值，以可变参数形式传入。 |

**返回值**

`number` — 最小参数。

**示例**

```javascript
return Math.min(2, 8, 5); // 2
```

### `Math.random()`

**参数**

无。

**返回值**

`number` — 伪随机数。

**示例**

```javascript
var index = Math.floor(Math.random() * 10);
return index;
```

### `Math.log(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 该值的自然对数。

**示例**

```javascript
return Math.round(Math.log(Math.E)); // 1
```

### `Math.pow(x, y)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `x` | `number` | 是 | 底数。 |
| `y` | `number` | 是 | 指数。 |

**返回值**

`number` — `x` 的 `y` 次幂。

**示例**

```javascript
return Math.pow(2, 3); // 8
```

### `Math.exp(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 应用于 `e` 的指数。 |

**返回值**

`number` — `e` 的 `value` 次幂。

**示例**

```javascript
return Math.round(Math.exp(Math.log(10))); // 10
```

### `Math.cos(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 弧度角。 |

**返回值**

`number` — 该角的余弦。

**示例**

```javascript
return Math.cos(0); // 1
```

### `Math.sin(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 弧度角。 |

**返回值**

`number` — 该角的正弦。

**示例**

```javascript
return Math.sin(Math.PI / 2); // 1
```

### `Math.tan(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 弧度角。 |

**返回值**

`number` — 该角的正切。

**示例**

```javascript
return Math.tan(0); // 0
```

### `Math.acos(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 反余弦（弧度）。

**示例**

```javascript
return Math.acos(1); // 0
```

### `Math.asin(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 反正弦（弧度）。

**示例**

```javascript
return Math.round(Math.asin(1) * Math.DEG_PER_RAD); // 90
```

### `Math.atan(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 反正切（弧度）。

**示例**

```javascript
return Math.atan(0); // 0
```

### `Math.ceil(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 向上取整到最近整数的值。

**示例**

```javascript
return Math.ceil(1.2); // 2
```

### `Math.floor(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 向下取整到最近整数的值。

**示例**

```javascript
return Math.floor(1.8); // 1
```

### `Math.round(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 是 | 输入数值。 |

**返回值**

`number` — 四舍五入到最近整数的值。

**示例**

```javascript
return Math.round(1.4); // 1
```
