# Array

可增长的通用数组，提供静态工厂辅助方法及标准集合方法。

[脚本 API 参考](API-Script-Reference)

## 概述

`Array` 存储异构元素，支持动态属性与增长。当元素类型不一致或集合大小事先未知时，应使用它。

对于固定大小的数值或布尔工作负载，优先选用紧凑数组，例如 [Int8Array](API-Int8Array)、[UInt8Array](API-UInt8Array)、[Int16Array](API-Int16Array)、[UInt16Array](API-UInt16Array)、[Int32Array](API-Int32Array)、[UInt32Array](API-UInt32Array)、[Int64Array](API-Int64Array)、[UInt64Array](API-UInt64Array)、[Float64Array](API-Float64Array) 或 [BooleanArray](API-BooleanArray)。这些类型将元素存储在连续的本地存储中，避免逐元素分配。

> [!NOTE]
> `Array.isArray` 仅对通用 `Array` 返回 `true`。紧凑数组返回 `false`。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new Array([capacity])` | `array` | 创建空数组，可选预留容量。 |
| `Array.from(iterable, [callback])` | `array` | 从可迭代值创建数组，可选映射每个项。 |
| `Array.isArray(value)` | `boolean` | 报告值是否为通用数组。 |
| `Array.of(...items)` | `array` | 根据提供的参数创建数组。 |
| `Array.withCapacity([capacity])` | `array` | 创建预留容量的空数组。 |
| `items.length` | `number` | 当前元素数量。 |
| `items.has(value)` | `boolean` | 报告数组是否包含某值。 |
| `items.indexOf(value, [fromIndex])` | `number` | 值的首次索引。 |
| `items.lastIndexOf(value, [fromIndex])` | `number` | 值的末次索引。 |
| `items.push(...values)` | `number` | 追加值并返回新长度。 |
| `items.pop()` | `any` | 移除并返回最后一项。 |
| `items.unshift(...values)` | `number` | 前置值并返回新长度。 |
| `items.shift()` | `any` | 移除并返回第一项。 |
| `items.concat(...values)` | `array` | 返回连接后的数组。 |
| `items.slice(start, [end])` | `array` | 返回浅层切片。 |
| `items.reverse()` | `array` | 原地反转数组。 |
| `items.sort()` | `array` | 原地排序数组。 |
| `items.join([separator])` | `string` | 将项连接为字符串。 |
| `items.find(callback)` | `any` | 满足谓词的第一项。 |
| `items.findIndex(callback)` | `number` | 首个匹配索引。 |
| `items.findLast(callback)` | `any` | 满足谓词的最后一项。 |
| `items.findLastIndex(callback)` | `number` | 末个匹配索引。 |
| `items.map(callback)` | `array` | 将项映射为新数组。 |
| `items.filter(callback)` | `array` | 返回满足谓词的项。 |
| `items.some(callback)` | `boolean` | 报告是否有任一项匹配。 |
| `items.every(callback)` | `boolean` | 报告是否每一项都匹配。 |
| `items.flat([depth])` | `array` | 扁平化嵌套数组。 |
| `items.reduce(callback)` | `any` | 使用累加器回调归约项。 |

## 构造函数

### `new Array([capacity])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `capacity` | `number` | 否 | 为后续增长预留的容量。 |

**返回值**

`array` — 空数组。

**行为**

单个数值参数仅预留容量，不会创建 `capacity` 个 null 槽位，因此新数组长度仍为 `0`。

**示例**

```javascript
var items = new Array(8);
items.push("first");
return items.length; // 1
```

## 属性

### `items.length`

**返回值**

`number` — 当前元素数量。

**示例**

```javascript
return ["a", "b"].length; // 2
```

## 方法

### `Array.from(iterable, [callback])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `iterable` | `object` | 是 | 要复制的可迭代值。 |
| `callback` | `function` | 否 | 应用于每个项的映射函数，调用形式为 `callback(value, index)`。 |

**返回值**

`array` — 包含复制后（可选映射后）项的新数组。

**示例**

```javascript
return Array.from([1, 2, 3], value => value * 2).join(","); // 2,4,6
```

### `Array.isArray(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要检查的值。 |

**返回值**

`boolean` — 值是否为通用数组。

**行为**

紧凑数组返回 `false`；仅通用 `Array` 返回 `true`。

**示例**

```javascript
return Array.isArray([1, 2]); // true
```

### `Array.of(...items)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `any` | 否 | 零个或多个元素，以可变参数形式传入。 |

**返回值**

`array` — 包含所提供元素的新数组。

**示例**

```javascript
return Array.of("a", "b").length; // 2
```

### `Array.withCapacity([capacity])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `capacity` | `number` | 否 | 为后续增长预留的容量。 |

**返回值**

`array` — 预留容量的空数组。

**行为**

当后续 `push` 调用次数已知时，可减少重新分配。返回的数组初始长度仍为 `0`。

**示例**

```javascript
var values = Array.withCapacity(100);
values.push(1);
return values.length; // 1
```

### `items.has(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要搜索的值。 |

**返回值**

`boolean` — 值是否存在。

**示例**

```javascript
return [1, 2, 3].has(2); // true
```

### `items.indexOf(value, [fromIndex])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要搜索的值。 |
| `fromIndex` | `number` | 否 | 正向搜索的起始索引。 |

**返回值**

`number` — 首个匹配索引；值不存在时为负值。

**示例**

```javascript
return [1, 2, 2].indexOf(2); // 1
```

### `items.lastIndexOf(value, [fromIndex])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要搜索的值。 |
| `fromIndex` | `number` | 否 | 反向搜索的起始索引。 |

**返回值**

`number` — 末个匹配索引；值不存在时为负值。

**示例**

```javascript
return [1, 2, 2].lastIndexOf(2); // 2
```

### `items.push(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | 是 | 要追加的一个或多个元素，以可变参数形式传入。 |

**返回值**

`number` — 新长度。

**行为**

原地修改数组。

**示例**

```javascript
var items = [1];
return items.push(2, 3); // 3
```

### `items.pop()`

**参数**

无。

**返回值**

`any` — 被移除的最后一项；空数组时为 `null`。

**行为**

原地移除最后一项。

**示例**

```javascript
var items = [1, 2];
return items.pop(); // 2
```

### `items.unshift(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | 是 | 要前置的一个或多个元素，以可变参数形式传入。 |

**返回值**

`number` — 新长度。

**行为**

原地移动现有元素，因此成本随数组长度增长。

**示例**

```javascript
var items = [2];
items.unshift(0, 1);
return items.join(","); // 0,1,2
```

### `items.shift()`

**参数**

无。

**返回值**

`any` — 被移除的第一项；空数组时为 `null`。

**行为**

原地移除第一项并将剩余元素前移。

**示例**

```javascript
var items = [1, 2];
return items.shift(); // 1
```

### `items.concat(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | 是 | 要追加的值或数组，以可变参数形式传入。 |

**返回值**

`array` — 新数组；原数组不变。

**示例**

```javascript
return [1].concat([2, 3], 4).join(","); // 1,2,3,4
```

### `items.slice(start, [end])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `start` | `number` | 是 | 要复制的首个元素的索引。 |
| `end` | `number` | 否 | 最后一个要复制元素之后的索引。 |

**返回值**

`array` — 所选范围的浅层副本。

**示例**

```javascript
return [0, 1, 2].slice(1).join(","); // 1,2
```

### `items.reverse()`

**参数**

无。

**返回值**

`array` — 本数组。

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

**返回值**

`array` — 本数组。

**行为**

使用运行时默认比较器原地排序。不支持自定义比较函数。

**示例**

```javascript
var items = [3, 1, 2];
return items.sort().join(","); // 1,2,3
```

### `items.join([separator])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `separator` | `string` | 否 | 插入项之间的文本。 |

**返回值**

`string` — 连接后的文本。

**示例**

```javascript
return ["a", "b", "c"].join("-"); // a-b-c
```

### `items.find(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`；首个真值结果选中该项。 |

**返回值**

`any` — 首个匹配值；无匹配时为 `null`。

**示例**

```javascript
return [1, 4, 7].find(value => value > 3); // 4
```

### `items.findIndex(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`。 |

**返回值**

`number` — 首个匹配索引；无匹配时为负值。

**示例**

```javascript
return [1, 4, 7].findIndex(value => value > 3); // 1
```

### `items.findLast(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`。 |

**返回值**

`any` — 末个匹配值；无匹配时为 `null`。

**示例**

```javascript
return [1, 4, 7].findLast(value => value > 3); // 7
```

### `items.findLastIndex(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`。 |

**返回值**

`number` — 末个匹配索引；无匹配时为负值。

**示例**

```javascript
return [1, 4, 7].findLastIndex(value => value > 3); // 2
```

### `items.map(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 映射函数，调用形式为 `callback(value, index)`。 |

**返回值**

`array` — 映射结果的新数组。

**示例**

```javascript
return [1, 2].map(value => value * 10).join(","); // 10,20
```

### `items.filter(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`。 |

**返回值**

`array` — 包含匹配项的新数组。

**示例**

```javascript
return [1, 2, 3].filter(value => value % 2 == 1).join(","); // 1,3
```

### `items.some(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`。 |

**返回值**

`boolean` — 是否有任一项匹配。

**示例**

```javascript
return [1, 2, 3].some(value => value > 2); // true
```

### `items.every(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 谓词，调用形式为 `callback(value, index)`。 |

**返回值**

`boolean` — 是否每一项都匹配。

**示例**

```javascript
return [1, 2, 3].every(value => value > 0); // true
```

### `items.flat([depth])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `depth` | `number` | 否 | 要扁平化的嵌套层数。默认为 `1`。 |

**返回值**

`array` — 扁平化后的新数组。

**示例**

```javascript
return [1, [2, [3]]].flat(2).join(","); // 1,2,3
```

### `items.reduce(callback)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `callback` | `function` | 是 | 累加器函数，调用形式为 `callback(accumulator, value, index)`。 |

**返回值**

`any` — 累加结果；空数组时为 `null`。

**行为**

没有种子参数。第一个元素成为初始累加器，回调从第二个元素开始。

**示例**

```javascript
return [1, 2, 3].reduce((sum, value) => sum + value); // 6
```
