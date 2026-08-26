# UInt32Array

固定长度的无符号 32 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

## 概述

`UInt32Array` 是用于分配高效无符号数值工作负载的原始类型支持数组，例如哈希、打包颜色与非负计数器。元素存储在连续的本地内存中，因此避免了通用 `Array` 的逐元素对象分配。

长度在构造时固定。不可用 `push`、`pop` 或删除元素；只能通过数值索引读写元素。

```javascript
var hashes = new UInt32Array(2);
hashes[0] = 4294967295;
return hashes[0]; // 4294967295
```

> [!WARNING]
> 在 `0` 到 `length - 1` 范围外索引会触发运行时错误。读写前请验证计算出的索引。

当值必须有符号时使用 `Int32Array`；当元素类型必须可变或集合需要增长时使用 `Array`。

## 构造函数

### `new UInt32Array([length])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | 否 | 非负元素数量。省略则创建空数组。 |

**返回值**

`UInt32Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var colors = new UInt32Array(4);
return colors[3]; // 0
```

## 属性

### `values.length`

**返回值**

`number` — 固定的元素数量。

**行为**

只读。对给定实例，该值永不改变。

**示例**

```javascript
return new UInt32Array(8).length; // 8
```

## 方法

### `values.fill([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | 否 | 写入每个元素的值。默认为 `0`。 |

**返回值**

`UInt32Array` — 本数组，可链式调用。

**行为**

存储前将值转换为无符号 32 位整数，并就地覆盖每个元素。

**示例**

```javascript
var colors = new UInt32Array(3);
colors.fill(16711680);
return colors[2]; // 16711680
```
