# BooleanArray

固定长度的布尔值紧凑数组。

[脚本 API 参考](API-Script-Reference)

## 概述

`BooleanArray` 是用于紧凑布尔状态的原始类型支持数组，例如访问标记集合、功能开关与占用表。元素存储在连续的本地内存中，初始值为 `false`。

长度在构造时固定。不可用 `push`、`pop` 或删除元素；只能通过数值索引读写元素。

```javascript
var visited = new BooleanArray(2);
visited[0] = true;
return visited[0]; // true
```

> [!WARNING]
> 在 `0` 到 `length - 1` 范围外索引会触发运行时错误。读写前请验证计算出的索引。

当元素类型必须可变或集合需要增长时，请改用 `Array`。

## 构造函数

### `new BooleanArray([length])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | 否 | 非负元素数量。省略则创建空数组。 |

**返回值**

`BooleanArray` — 固定长度数组，元素初始为 `false`。

**示例**

```javascript
var flags = new BooleanArray(4);
return flags[3]; // false
```

## 属性

### `values.length`

**返回值**

`number` — 固定的元素数量。

**行为**

只读。对给定实例，该值永不改变。

**示例**

```javascript
return new BooleanArray(6).length; // 6
```

## 方法

### `values.fill([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `boolean` | 否 | 写入每个元素的值。默认为 `false`。 |

**返回值**

`BooleanArray` — 本数组，可链式调用。

**行为**

每个元素都会被就地覆盖为经 AuroraScript 真值规则转换后的布尔值。

**示例**

```javascript
var ready = new BooleanArray(3);
ready.fill(true);
return ready[2]; // true
```
