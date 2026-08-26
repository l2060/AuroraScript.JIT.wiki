# Int64Array

固定长度的有符号 64 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

## 概述

`Int64Array` 是用于宽有符号整数数据的原始类型支持数组，例如 tick 值、字节偏移与大标识符。元素存储在连续的本地内存中，因此避免了通用 `Array` 的逐元素对象分配。

长度在构造时固定。不可用 `push`、`pop` 或删除元素；只能通过数值索引读写元素。

```javascript
var offsets = new Int64Array(2);
offsets[0] = -1099511627776;
return offsets[0]; // -1099511627776
```

> [!WARNING]
> 在 `0` 到 `length - 1` 范围外索引会触发运行时错误。读写前请验证计算出的索引。

> [!NOTE]
> 脚本 `number` 值为双精度浮点。超出 `Number.MIN_SAFE_INTEGER` 至 `Number.MAX_SAFE_INTEGER` 范围的整数无法作为脚本 number 精确表示，因此在写入或读出数组时可能损失精度。

## 构造函数

### `new Int64Array([length])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | 否 | 非负元素数量。省略则创建空数组。 |

**返回值**

`Int64Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var ticks = new Int64Array(4);
return ticks[3]; // 0
```

## 属性

### `values.length`

**返回值**

`number` — 固定的元素数量。

**行为**

只读。对给定实例，该值永不改变。

**示例**

```javascript
return new Int64Array(8).length; // 8
```

## 方法

### `values.fill([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 否 | 写入每个元素的值。默认为 `0`。 |

**返回值**

`Int64Array` — 本数组，可链式调用。

**行为**

存储前将值转换为有符号 64 位整数，并就地覆盖每个元素。

**示例**

```javascript
var ticks = new Int64Array(3);
ticks.fill(1000);
return ticks[2]; // 1000
```
