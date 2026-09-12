# HashMap

面向频繁按键查找的键值集合。

[脚本 API 参考](API-Script-Reference)

## 概述

`HashMap` 是面向键的集合。原始类型键按值比较，对象键按身份比较。读取从未设置的键返回 `null` 而非抛出错误。`typeof` 返回 `"HashMap"`；宿主 `ScriptDatum.Kind` 仍为 `Object`。

> [!NOTE]
> 键迭代顺序不受保证。请勿依赖 `keys` 或 `values` 在运行之间或变更后的顺序。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new HashMap([capacity])` | `HashMap` | 创建空映射，可选预留容量。 |
| `map.keys` | `array` | 当前键的快照数组。 |
| `map.values` | `array` | 当前值的快照数组。 |
| `map.size` | `number` | 当前条目数量。 |
| `map.has(key)` | `boolean` | 报告键是否存在。 |
| `map.set(key, value)` | `null` | 添加或替换键的值。 |
| `map.get(key)` | `any` | 读取键的值。 |
| `map.getOrInsert(key, value)` | `any` | 读取值，键缺失时插入默认值。 |
| `map.delete(key)` | `null` | 删除键。 |
| `map.clear()` | `null` | 删除全部条目。 |

## 构造函数

### `new HashMap([capacity])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `capacity` | `number` | No | 要预留的初始容量。 |

**Returns**

`HashMap` — 空映射。

**行为**

容量仅影响预分配。不会创建条目，因此 `size` 仍从 `0` 开始。

**示例**

```javascript
var cache = new HashMap(16);
return cache.size; // 0
```

## 属性

### `map.keys`

**Returns**

`array` — 包含当前键的新数组。

**行为**

每次读取都会构建新的快照数组。后续对映射的变更不会反映到已捕获的数组中。

**示例**

```javascript
var map = new HashMap();
map.set("left", 1);
return map.keys[0]; // "left"
```

### `map.values`

**Returns**

`array` — 包含当前值的新数组。

**行为**

每次读取都会构建新的快照数组，顺序与 `keys` 相同。

**示例**

```javascript
var map = new HashMap();
map.set("left", 1);
return map.values[0]; // 1
```

### `map.size`

**Returns**

`number` — 当前条目数量。

**示例**

```javascript
var map = new HashMap();
map.set("a", 1);
map.set("b", 2);
return map.size; // 2
```

## 方法

### `map.has(key)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | Yes | 要检测的键。 |

**Returns**

`boolean` — 键是否存在。

**行为**

当 `null` 是有效存储值时，请使用 `has` 而非将 `get` 与 `null` 比较。

**示例**

```javascript
var map = new HashMap();
map.set("ready", true);
return map.has("ready"); // true
```

### `map.set(key, value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | Yes | 查找键。 |
| `value` | `any` | Yes | 要存储的值。 |

**Returns**

`null`。

**行为**

添加条目，或键已存在时替换值。

**示例**

```javascript
var map = new HashMap();
map.set("theme", "dark");
return map.get("theme"); // "dark"
```

### `map.get(key)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | Yes | 要读取的键。 |

**Returns**

`any` — 存储的值，键缺失时为 `null`。

**示例**

```javascript
var map = new HashMap();
map.set("count", 3);
return map.get("count"); // 3
```

### `map.getOrInsert(key, value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | Yes | 查找键。 |
| `value` | `any` or `HashMapValueFactory` | Yes | 键缺失时要插入的值，或接收键并产生值的回调。 |

**Returns**

`any` — 已有值或新插入的值。

**行为**

传入回调可延迟构建默认值，适用于默认值构建成本较高的情况。

**示例**

```javascript
var cache = new HashMap();
var value = cache.getOrInsert("answer", () => 42);
return value; // 42
```

### `map.delete(key)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | Yes | 要删除的键。 |

**Returns**

`null`。

**行为**

删除键及其值。删除不存在的键是无操作，不会创建条目。

**示例**

```javascript
var map = new HashMap();
map.set("temporary", 1);
map.delete("temporary");
return map.has("temporary"); // false
```

### `map.clear()`

**参数**

无。

**Returns**

`null`。

**行为**

删除全部条目并将 `size` 重置为 `0`。

**示例**

```javascript
var map = new HashMap();
map.set("a", 1);
map.clear();
return map.size; // 0
```
