# BooleanArray

固定长度的布尔值紧凑数组。

[脚本 API 参考](API-Script-Reference)

`new BooleanArray(length)` 使用连续的原生 `bool` 存储，初始值为 `false`。适用于访问标记集、特性标志与占用表。长度固定；请通过索引或 `fill` 更新元素，因为 `push` 与 `pop` 不可用。

## 概述

`BooleanArray` 是用于紧凑布尔状态（如访问标记集、特性标志与占用表）的原生支持数组。元素位于连续原生存储中，初始为 `false`。

长度在构造时固定。`push`、`pop` 与元素删除不可用；通过数值索引读写元素。

```javascript
var visited = new BooleanArray(2);
visited[0] = true;
return visited[0]; // true
```

> [!WARNING]
> 在 `0` 到 `length - 1` 之外索引会引发运行时错误。读写前请验证计算出的索引。

当元素类型必须变化或集合需要增长时，请改用 `Array`。

## 构造函数

### `new BooleanArray([length])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | No | 非负元素数量。省略则创建空数组。 |

**Returns**

`BooleanArray` — 固定长度数组，元素初始为 `false`。

**示例**

```javascript
var flags = new BooleanArray(4);
return flags[3]; // false
```

## 属性

### `values.length`

**Returns**

`number` — 固定元素数量。

**行为**

只读。对给定实例该值永不改变。

**示例**

```javascript
return new BooleanArray(6).length; // 6
```

## 方法

### `values.fill([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `boolean` | No | 写入每个元素的值。默认为 `false`。 |

**Returns**

`BooleanArray` — 本数组，可链式调用。

**行为**

每个元素会被原地覆盖为经 AuroraScript 真值规则转换后的布尔值。

**示例**

```javascript
var ready = new BooleanArray(3);
ready.fill(true);
return ready[2]; // true
```
