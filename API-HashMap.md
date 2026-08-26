# HashMap

面向频繁按键查找的键值集合。

[脚本 API 参考](API-Script-Reference)

## 概述

`HashMap` 是面向键的集合。原始类型键按值比较，对象键按身份比较。读取从未设置的键返回 `null`，而非抛出错误。

> [!NOTE]
> 键的迭代顺序不保证。变更后或多次运行之间，请勿依赖 `keys` 或 `values` 的顺序。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new HashMap([capacity])` | `HashMap` | 创建空映射，可选预留容量。 |
| `map.keys` | `array` | 当前键的快照数组。 |
| `map.values` | `array` | 当前值的快照数组。 |
| `map.size` | `number` | 当前条目数量。 |
| `map.has(key)` | `boolean` | 报告键是否存在。 |
| `map.set(key, value)` | `null` | 添加或替换键对应的值。 |
| `map.get(key)` | `any` | 读取键对应的值。 |
| `map.getOrInsert(key, value)` | `any` | 读取值；键不存在时插入默认值。 |
| `map.delete(key)` | `null` | 删除键。 |
| `map.clear()` | `null` | 删除全部条目。 |

## 构造函数

### `new HashMap([capacity])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `capacity` | `number` | 否 | 预留的初始容量。 |

**返回值**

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

**返回值**

`array` — 包含当前键的新数组。

**行为**

每次读取都会构建新的快照数组。之后对映射的变更不会反映到已捕获的数组中。

**示例**

```javascript
var map = new HashMap();
map.set("left", 1);
return map.keys[0]; // "left"
```

### `map.values`

**返回值**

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

**返回值**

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

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | 是 | 要检测的键。 |

**返回值**

`boolean` — 键是否存在。

**行为**

当 `null` 是合法存储值时，请用 `has` 而非将 `get` 与 `null` 比较。

**示例**

```javascript
var map = new HashMap();
map.set("ready", true);
return map.has("ready"); // true
```

### `map.set(key, value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | 是 | 查找键。 |
| `value` | `any` | 是 | 要存储的值。 |

**返回值**

`null`。

**行为**

添加条目；键已存在时替换其值。

**示例**

```javascript
var map = new HashMap();
map.set("theme", "dark");
return map.get("theme"); // "dark"
```

### `map.get(key)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | 是 | 要读取的键。 |

**返回值**

`any` — 存储的值；键不存在时返回 `null`。

**示例**

```javascript
var map = new HashMap();
map.set("count", 3);
return map.get("count"); // 3
```

### `map.getOrInsert(key, value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | 是 | 查找键。 |
| `value` | `any` | 是 | 键不存在时要插入的值，或接收键并产生值的回调。 |

**返回值**

`any` — 已有值，或新插入的值。

**行为**

传入回调可延迟构建默认值，适合默认值开销较大的场景。

**示例**

```javascript
var cache = new HashMap();
var value = cache.getOrInsert("answer", () => 42);
return value; // 42
```

### `map.delete(key)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `key` | `any` | 是 | 要删除的键。 |

**返回值**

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

**返回值**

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
