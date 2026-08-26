# Float64Array

固定长度的 64 位浮点数紧凑数组。

[脚本 API 参考](API-Script-Reference)

## 概述

`Float64Array` 是用于分配高效浮点工作负载的原始类型支持数组。元素存储在连续的本地 `double` 内存中，可保存小数、一般数值、`NaN` 与无穷大。

长度在构造时固定。不可用 `push`、`pop` 或删除元素；只能通过数值索引读写元素。

```javascript
var weights = new Float64Array(2);
weights[0] = 1.25;
return weights[0]; // 1.25
```

> [!WARNING]
> 在 `0` 到 `length - 1` 范围外索引会触发运行时错误。读写前请验证计算出的索引。

当每个元素都是整数时使用 `Int32Array`；当元素类型必须可变或集合需要增长时使用 `Array`。

## 构造函数

### `new Float64Array([length])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | 否 | 非负元素数量。省略则创建空数组。 |

**返回值**

`Float64Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var rates = new Float64Array(4);
return rates[3]; // 0
```

## 属性

### `values.length`

**返回值**

`number` — 固定的元素数量。

**行为**

只读。对给定实例，该值永不改变。

**示例**

```javascript
return new Float64Array(5).length; // 5
```

## 方法

### `values.fill([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 否 | 写入每个元素的值。默认为 `0`。 |

**返回值**

`Float64Array` — 本数组，可链式调用。

**行为**

每个元素都会被就地覆盖为经数值转换后的值。

**示例**

```javascript
var rates = new Float64Array(3);
rates.fill(0.5);
return rates[1]; // 0.5
```
