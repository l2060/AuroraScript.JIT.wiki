# Int32Array

固定长度的有符号 32 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

## 概述

`Int32Array` 是用于分配高效数值工作负载的原始类型支持数组，例如索引、距离、计数器与紧凑数值循环。元素存储在连续的本地 `int` 内存中，因此避免了通用 `Array` 的逐元素对象分配。

长度在构造时固定。不可用 `push`、`pop` 或删除元素；只能通过数值索引读写元素。

```javascript
var scores = new Int32Array(3);
scores[0] = 42;
return scores[0]; // 42
```

> [!WARNING]
> 在 `0` 到 `length - 1` 范围外索引会触发运行时错误。读写前请验证计算出的索引。

当元素类型必须可变或集合需要增长时，请改用 `Array`。

## 构造函数

### `new Int32Array([length])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | 否 | 非负元素数量。省略则创建空数组。 |

**返回值**

`Int32Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var counters = new Int32Array(4);
return counters[3]; // 0
```

## 属性

### `values.length`

**返回值**

`number` — 固定的元素数量。

**行为**

只读。对给定实例，该值永不改变。

**示例**

```javascript
return new Int32Array(4).length; // 4
```

## 方法

### `values.fill([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 否 | 写入每个元素的值。默认为 `0`。 |

**返回值**

`Int32Array` — 本数组，可链式调用。

**行为**

存储前将值转换为有符号 32 位整数，并就地覆盖每个元素。

**示例**

```javascript
var slots = new Int32Array(3);
slots.fill(7);
return slots[2]; // 7
```
