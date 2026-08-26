# Int8Array

固定长度的有符号 8 位整数紧凑数组。

[脚本 API 参考](API-Script-Reference)

`new Int8Array(length)` 创建初始为零的连续 `sbyte` 存储。长度只读，`push`/`pop` 不可用；索引读写会转换为有符号 8 位整数，适用于紧凑状态、图块数据与标志表。

## 概述

`Int8Array` 是用于紧凑有符号字节数据（如小范围状态、图块数据或标志表）的原生支持数组。元素位于连续原生存储中，因此避免了一般 `Array` 的逐元素对象分配。`typeof` 返回 `"Int8Array"`；宿主 `ScriptDatum.Kind` 仍为 `Object`。

长度在构造时固定。`push`、`pop` 与元素删除不可用；通过数值索引读写元素。

```javascript
var flags = new Int8Array(2);
flags[1] = -1;
return flags[1]; // -1
```

> [!WARNING]
> 在 `0` 到 `length - 1` 之外索引会引发运行时错误。读写前请验证计算出的索引。

当元素类型必须变化或集合需要增长时，请改用 `Array`。

## 构造函数

### `new Int8Array([length])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | No | 非负元素数量。省略则创建空数组。 |

**Returns**

`Int8Array` — 固定长度数组，元素初始为 `0`。

**示例**

```javascript
var bytes = new Int8Array(3);
return bytes[0]; // 0
```

## 属性

### `values.length`

**Returns**

`number` — 固定元素数量。

**行为**

只读。对给定实例该值永不改变。

**示例**

```javascript
return new Int8Array(8).length; // 8
```

## 方法

### `values.fill([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | No | 写入每个元素的值。默认为 `0`。 |

**Returns**

`Int8Array` — 本数组，可链式调用。

**行为**

值在存储前转换为有符号 8 位整数，每个元素会被原地覆盖。

**示例**

```javascript
var bytes = new Int8Array(2);
bytes.fill(3);
return bytes[0]; // 3
```
