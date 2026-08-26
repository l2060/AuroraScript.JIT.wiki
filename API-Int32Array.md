# Int32Array

固定长度的有符号 32 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

`new Int32Array(length)` 使用初始为零的连续 `int` 存储。适用于索引、距离、计数器、位运算与数值热循环。长度固定，`push`/`pop` 不可用。

## 概述

`Int32Array` 是用于分配高效数值工作负载（如索引、距离、计数器与紧凑数值循环）的原生支持数组。元素位于连续原生 `int` 存储中，因此避免了一般 `Array` 的逐元素对象分配。

长度在构造时固定。`push`、`pop` 与元素删除不可用；通过数值索引读写元素。

```javascript
var scores = new Int32Array(3);
scores[0] = 42;
return scores[0]; // 42
```

> [!WARNING]
> 在 `0` 到 `length - 1` 之外索引会引发运行时错误。读写前请验证计算出的索引。

当元素类型必须变化或集合需要增长时，请改用 `Array`。

## 构造函数

### `new Int32Array([length])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | No | 非负元素数量。省略则创建空数组。 |

**Returns**

`Int32Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var counters = new Int32Array(4);
return counters[3]; // 0
```

## 属性

### `values.length`

**Returns**

`number` — 固定元素数量。

**行为**

只读。对给定实例该值永不改变。

**示例**

```javascript
return new Int32Array(4).length; // 4
```

## 方法

### `values.fill([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | No | 写入每个元素的值。默认为 `0`。 |

**Returns**

`Int32Array` — 本数组，可链式调用。

**行为**

值在存储前转换为有符号 32 位整数，每个元素会被原地覆盖。

**示例**

```javascript
var slots = new Int32Array(3);
slots.fill(7);
return slots[2]; // 7
```
