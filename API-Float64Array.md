# Float64Array

固定长度的 64 位浮点数紧凑数组。

[脚本 API 参考](API-Script-Reference)

`new Float64Array(length)` 使用连续的原生 `double` 存储，支持分数、`NaN` 以及正/负无穷。长度固定；适用于数值计算与对分配敏感的浮点循环，而 `push` 与 `pop` 不可用。

## 概述

`Float64Array` 是用于分配高效浮点工作负载的原生支持数组。元素位于连续原生 `double` 存储中，可保存分数、一般数值、`NaN` 与无穷。

长度在构造时固定。`push`、`pop` 与元素删除不可用；通过数值索引读写元素。

```javascript
var weights = new Float64Array(2);
weights[0] = 1.25;
return weights[0]; // 1.25
```

> [!WARNING]
> 在 `0` 到 `length - 1` 之外索引会引发运行时错误。读写前请验证计算出的索引。

当每个元素都是整数时使用 `Int32Array`；需要紧凑单精度时使用 [Float32Array](API-Float32Array)；当元素类型必须变化或集合需要增长时使用 `Array`。

## 构造函数

### `new Float64Array([length])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | No | 非负元素数量。省略则创建空数组。 |

**Returns**

`Float64Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var rates = new Float64Array(4);
return rates[3]; // 0
```

## 属性

### `values.length`

**Returns**

`number` — 固定元素数量。

**行为**

只读。对给定实例该值永不改变。

**示例**

```javascript
return new Float64Array(5).length; // 5
```

## 方法

### `values.fill([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | No | 写入每个元素的值。默认为 `0`。 |

**Returns**

`Float64Array` — 本数组，可链式调用。

**行为**

每个元素会被原地覆盖为经数值转换后的值。

**示例**

```javascript
var rates = new Float64Array(3);
rates.fill(0.5);
return rates[1]; // 0.5
```
