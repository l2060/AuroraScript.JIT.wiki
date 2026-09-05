# UInt64Array

固定长度的无符号 64 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

`new UInt64Array(length)` 使用初始为零的连续 `ulong` 存储。脚本读写元素为精确 `uint64`（`typeof` 为 `"uint64"`）。适用于 64 位哈希、掩码与大序列号。

## 概述

`UInt64Array` 是用于宽非负整数数据（如 64 位哈希、位掩码与大序列号）的原生支持数组。元素位于连续原生存储中，因此避免了一般 `Array` 的逐元素对象分配。

长度在构造时固定。`push`、`pop` 与元素删除不可用；通过数值索引读写元素。

```javascript
var masks = new UInt64Array(2);
masks[0] = 18446744073709551615UL;
return typeof masks[0]; // "uint64"
```

> [!WARNING]
> 在 `0` 到 `length - 1` 之外索引会引发运行时错误。读写前请验证计算出的索引。

> [!NOTE]
> 元素是精确 `uint64`，不是 `Number`。需要文本往返时使用 `tdoc UInt64Array [...]` 或 `tdoc UInt64`。

## 构造函数

### `new UInt64Array([length])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | No | 非负元素数量。省略则创建空数组。 |

**Returns**

`UInt64Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var sequences = new UInt64Array(4);
return sequences[3]; // 0
```

## 属性

### `values.length`

**Returns**

`number` — 固定元素数量。

**行为**

只读。对给定实例该值永不改变。

**示例**

```javascript
return new UInt64Array(8).length; // 8
```

## 方法

### `values.fill([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | No | 写入每个元素的值。默认为 `0`。 |

**Returns**

`UInt64Array` — 本数组，可链式调用。

**行为**

值在存储前转换为无符号 64 位整数，每个元素会被原地覆盖。

**示例**

```javascript
var masks = new UInt64Array(3);
masks.fill(1024);
return masks[2]; // 1024
```
