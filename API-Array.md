# Array

可增长的通用数组，含静态工厂辅助方法与集合方法。

[脚本 API 参考](API-Script-Reference)

## 脚本语法

当元素类型可能不同或集合必须增长时使用通用 array：

```aurorascript
var values = [1, "two", null];
values.push(3);
var copy = [...values];
var slots = new Array(3);       // 3 个 null 槽位
var reserved = Array.withCapacity(100); // length 仍为 0
return [values.length, copy.length, slots[0], reserved.length];
```

Array 字面量支持省略元素（变为 `null`）与 `...` 展开。对已知长度、同构数值或布尔集合，请使用[紧凑数组](API-Int32Array)：固定长度且连续原生存储，而通用 `Array` 支持 `push`、`pop` 与混合值。

## 概述

`Array` 存储异构元素，支持动态属性与增长。元素类型变化或集合大小事先未知时使用。

对固定大小的数值或布尔工作负载，优先使用 [Int8Array](API-Int8Array)、[UInt8Array](API-UInt8Array)、[Int16Array](API-Int16Array)、[UInt16Array](API-UInt16Array)、[Int32Array](API-Int32Array)、[UInt32Array](API-UInt32Array)、[Int64Array](API-Int64Array)、[UInt64Array](API-UInt64Array)、[Float32Array](API-Float32Array)、[Float64Array](API-Float64Array) 或 [BooleanArray](API-BooleanArray) 等紧凑数组。这些类型将元素存放在连续原生存储中，避免逐元素分配。

> [!NOTE]
> `Array.isArray` 仅对通用 `Array` 报告 `true`。紧凑数组返回 `false`。

## Array 字面量语法

方括号创建可增长的通用 `Array`。元素可以是任意 AuroraScript 值，展开元素将现有 array 展开到新 array 中。

```aurorascript
var values = [1, , 3, ...[4, 5]];
return values; // [1, null, 3, 4, 5]
```

省略的元素变为 `null`。`new Array(length)` 创建该数量的 `null` 槽位，而 `Array.withCapacity(capacity)` 预留存储但不改变 length。仅当需要为后续 `push` 预留空间时使用后者。

> [!NOTE]
> `[...]` 字面量始终创建通用 `Array`。紧凑数组没有元素列表字面量；请显式构造，例如 `new Int32Array(length)`，再赋值索引。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new Array([length])` | `array` | 创建含 `length` 个 null 槽位的 array，省略则为空 array。 |
| `Array.from(iterable, [callback])` | `array` | 从可迭代值创建 array，可选映射每项。 |
| `Array.isArray(value)` | `boolean` | 报告值是否为通用 array。 |
| `Array.of(...items)` | `array` | 从所供参数创建 array。 |
| `Array.withCapacity([capacity])` | `array` | 创建预留容量的空 array。 |
| `items.length` | `number` | 可读写的当前元素数量。缩短会清除尾部元素，增长会追加 `null` 槽位。 |
| `items.has(value)` | `boolean` | 报告 array 是否包含某值。 |
| `items.indexOf(value, [fromIndex])` | `number` | 值的首次索引。 |
| `items.lastIndexOf(value, [fromIndex])` | `number` | 值的末次索引。 |
| `items.push(...values)` | `number` | 追加值并返回新 length。 |
| `items.pop()` | `any` | 移除并返回最后一项。 |
| `items.unshift(...values)` | `number` | 前置值并返回新 length。 |
| `items.shift()` | `any` | 移除并返回第一项。 |
| `items.concat(...values)` | `array` | 返回连接后的 array。 |
| `items.slice(start, [end])` | `array` | 返回浅切片。 |
| `items.reverse()` | `array` | 原地反转 array。 |
| `items.sort()` | `array` | 原地排序 array。 |
| `items.join([separator])` | `string` | 将项连接为 string。 |
| `items.find(callback)` | `any` | 首个匹配谓词的元素。 |
| `items.findIndex(callback)` | `number` | 首个匹配索引。 |
| `items.findLast(callback)` | `any` | 末个匹配谓词的元素。 |
| `items.findLastIndex(callback)` | `number` | 末个匹配索引。 |
| `items.map(callback)` | `array` | 映射为新 array。 |
| `items.filter(callback)` | `array` | 返回匹配谓词的元素。 |
| `items.some(callback)` | `boolean` | 报告是否有元素匹配。 |
| `items.every(callback)` | `boolean` | 报告是否全部元素匹配。 |
| `items.flat([depth])` | `array` | 扁平化嵌套 array。 |
| `items.reduce(callback)` | `any` | 用累加器回调归约元素。 |

## 构造函数

### `new Array([length])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `length` | `number` | No | 初始 `null` 槽位数量。 |

**Returns**

`array` — 初始槽位含 `null` 的 array。

**行为**

单个数值参数创建该数量的 `null` 槽位。需要预留存储且初始 length 为 `0` 时使用 `Array.withCapacity`。

**示例**

```javascript
var items = new Array(8);
items.push("first");
return [items.length, items[0], items[8]]; // [9, null, "first"]
```

## 属性

### `items.length`

**Returns**

`number` — 当前元素数量。

**行为**

`length` 可写。赋予较小的非负整数会截断数组并清除被移除的元素；赋予较大的值会在尾部追加 `null` 槽位。

**示例**

```javascript
var items = [1, 2, 3];
items.length = 1;
items.length = 3;
return items; // [1, null, null]
```

## 方法

### `Array.from(iterable, [callback])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `iterable` | `object` | Yes | 要复制的可迭代值。 |
| `callback` | `ArrayMapCallback` | No | 应用于每项的映射函数，调用形式为 `callback(value, index)`。 |

**Returns**

`array` — 包含复制后（可选映射后）项的新 array。

**示例**

```javascript
return Array.from([1, 2, 3], value => value * 2).join(","); // 2,4,6
```

### `Array.isArray(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要检查的值。 |

**Returns**

`boolean` — 值是否为通用 array。

**行为**

紧凑数组返回 `false`；仅通用 `Array` 返回 `true`。

**示例**

```javascript
return Array.isArray([1, 2]); // true
```

### `Array.of(...items)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `items` | `any` | No | 零个或多个元素，以可变参数传入。 |

**Returns**

`array` — 包含所供元素的新 array。

**示例**

```javascript
return Array.of("a", "b").length; // 2
```

### `Array.withCapacity([capacity])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `capacity` | `number` | No | 为后续增长预留的容量。 |

**Returns**

`array` — 预留容量的空 array。

**行为**

当已知后续 `push` 次数时可减少重新分配。返回的 array 仍以 length `0` 开始。

**示例**

```javascript
var values = Array.withCapacity(100);
values.push(1);
return values.length; // 1
```

### `items.has(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要搜索的值。 |

**Returns**

`boolean` — 值是否存在。

**示例**

```javascript
return [1, 2, 3].has(2); // true
```

### `items.indexOf(value, [fromIndex])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要搜索的值。 |
| `fromIndex` | `number` | No | 正向搜索起始索引。 |

**Returns**

`number` — 首次匹配索引，值缺失时为负值。

**示例**

```javascript
return [1, 2, 2].indexOf(2); // 1
```

### `items.lastIndexOf(value, [fromIndex])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要搜索的值。 |
| `fromIndex` | `number` | No | 反向搜索起始索引。 |

**Returns**

`number` — 末次匹配索引，值缺失时为负值。

**示例**

```javascript
return [1, 2, 2].lastIndexOf(2); // 2
```

### `items.push(...values)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | Yes | 要追加的一个或多个元素，以可变参数传入。 |

**Returns**

`number` — 新 length。

**行为**

原地变更 array。

**示例**

```javascript
var items = [1];
return items.push(2, 3); // 3
```

### `items.pop()`

**参数**

无。

**Returns**

`any` — 移除的最后一项，空 array 时为 `null`。

**行为**

原地移除最后一项。

**示例**

```javascript
var items = [1, 2];
return items.pop(); // 2
```

### `items.unshift(...values)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | Yes | 要前置的一个或多个元素，以可变参数传入。 |

**Returns**

`number` — 新 length。

**行为**

原地移动现有元素，因此成本随 array 长度增长。

**示例**

```javascript
var items = [2];
items.unshift(0, 1);
return items.join(","); // 0,1,2
```

### `items.shift()`

**参数**

无。

**Returns**

`any` — 移除的第一项，空 array 时为 `null`。

**行为**

原地移除第一项并将剩余元素下移。

**示例**

```javascript
var items = [1, 2];
return items.shift(); // 1
```

### `items.concat(...values)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | Yes | 要追加的值或 array，以可变参数传入。 |

**Returns**

`array` — 新 array；原 array 不变。

**示例**

```javascript
return [1].concat([2, 3], 4).join(","); // 1,2,3,4
```

### `items.slice(start, [end])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `start` | `number` | Yes | 要复制的首个元素索引。 |
| `end` | `number` | No | 最后要复制的元素之后的索引。 |

**Returns**

`array` — 所选范围的浅拷贝。

**示例**

```javascript
return [0, 1, 2].slice(1).join(","); // 1,2
```

### `items.reverse()`

**参数**

无。

**Returns**

`array` — 本 array。

**行为**

原地反转元素。

**示例**

```javascript
var items = [1, 2, 3];
return items.reverse().join(","); // 3,2,1
```

### `items.sort()`

**参数**

无。

**Returns**

`array` — 本 array。

**行为**

使用运行时默认比较器原地排序。不支持自定义比较函数。

**示例**

```javascript
var items = [3, 1, 2];
return items.sort().join(","); // 1,2,3
```

### `items.join([separator])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `separator` | `string` | No | 项之间插入的文本。 |

**Returns**

`string` — 连接后的文本。

**示例**

```javascript
return ["a", "b", "c"].join("-"); // a-b-c
```

### `items.find(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`；首个真值结果选中该项。 |

**Returns**

`any` — 首个匹配值，无匹配时为 `null`。

**示例**

```javascript
return [1, 4, 7].find(value => value > 3); // 4
```

### `items.findIndex(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`。 |

**Returns**

`number` — 首个匹配索引，无匹配时为负值。

**示例**

```javascript
return [1, 4, 7].findIndex(value => value > 3); // 1
```

### `items.findLast(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`。 |

**Returns**

`any` — 末个匹配值，无匹配时为 `null`。

**示例**

```javascript
return [1, 4, 7].findLast(value => value > 3); // 7
```

### `items.findLastIndex(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`。 |

**Returns**

`number` — 末个匹配索引，无匹配时为负值。

**示例**

```javascript
return [1, 4, 7].findLastIndex(value => value > 3); // 2
```

### `items.map(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayMapCallback` | Yes | 映射函数，调用形式为 `callback(value, index)`。 |

**Returns**

`array` — 映射结果的新 array。

**示例**

```javascript
return [1, 2].map(value => value * 10).join(","); // 10,20
```

### `items.filter(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`。 |

**Returns**

`array` — 包含匹配项的新 array。

**示例**

```javascript
return [1, 2, 3].filter(value => value % 2 == 1).join(","); // 1,3
```

### `items.some(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`。 |

**Returns**

`boolean` — 是否有元素匹配。

**示例**

```javascript
return [1, 2, 3].some(value => value > 2); // true
```

### `items.every(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayPredicateCallback` | Yes | 谓词，调用形式为 `callback(value, index)`。 |

**Returns**

`boolean` — 是否全部元素匹配。

**示例**

```javascript
return [1, 2, 3].every(value => value > 0); // true
```

### `items.flat([depth])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `depth` | `number` | No | 要扁平化的嵌套层数。默认为 `1`。 |

**Returns**

`array` — 扁平化后的新 array。

**示例**

```javascript
return [1, [2, [3]]].flat(2).join(","); // 1,2,3
```

### `items.reduce(callback)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `callback` | `ArrayReduceCallback` | Yes | 累加器函数，调用形式为 `callback(accumulator, value, index)`。 |

**Returns**

`any` — 累加结果，空 array 时为 `null`。

**行为**

没有种子参数。第一个元素成为初始累加器，回调从第二个元素开始。

**示例**

```javascript
return [1, 2, 3].reduce((sum, value) => sum + value); // 6
```
