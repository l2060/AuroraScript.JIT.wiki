# Int16Array

固定长度的有符号 16 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

## 概述

`Int16Array` 是用于紧凑有符号短整型数据的原始类型支持数组，例如音频采样、坐标增量与中范围计数器。元素存储在连续的本地内存中，因此避免了通用 `Array` 的逐元素对象分配。

长度在构造时固定。不可用 `push`、`pop` 或删除元素；只能通过数值索引读写元素。

```javascript
var samples = new Int16Array(2);
samples[0] = -1024;
return samples[0]; // -1024
```

> [!WARNING]
> 在 `0` 到 `length - 1` 范围外索引会触发运行时错误。读写前请验证计算出的索引。

当有符号 16 位整数范围不足时使用 `Int32Array`；当元素类型必须可变或集合需要增长时使用 `Array`。

## 构造函数

### `new Int16Array([length])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | 否 | 非负元素数量。省略则创建空数组。 |

**返回值**

`Int16Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var deltas = new Int16Array(4);
return deltas[3]; // 0
```

## 属性

### `values.length`

**返回值**

`number` — 固定的元素数量。

**行为**

只读。对给定实例，该值永不改变。

**示例**

```javascript
return new Int16Array(8).length; // 8
```

## 方法

### `values.fill([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 否 | 写入每个元素的值。默认为 `0`。 |

**返回值**

`Int16Array` — 本数组，可链式调用。

**行为**

存储前将值转换为有符号 16 位整数，并就地覆盖每个元素。

**示例**

```javascript
var samples = new Int16Array(3);
samples.fill(-5);
return samples[2]; // -5
```
