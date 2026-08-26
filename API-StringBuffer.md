# StringBuffer

用于大量增量字符串构建的可变缓冲区。

[脚本 API 参考](API-Script-Reference)

## 概述

`StringBuffer` 用于构建大量文本，通常在循环内，避免每次拼接分配中间字符串。用 `toString` 读取结果以保持缓冲区可用，或用 `stringAndRelease` 取走文本并确定性地释放缓冲区。`typeof` 返回 `"StringBuffer"`；宿主 `ScriptDatum.Kind` 仍为 `Object`。

> [!WARNING]
> 在 `release` 或 `stringAndRelease` 之后请勿继续使用实例。此时缓冲区资源已释放。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new StringBuffer([initialValue])` | `StringBuffer` | 创建缓冲区，可选以文本初始化。 |
| `buffer.append(...values)` | `null` | 追加值。 |
| `buffer.appendLine(...values)` | `null` | 追加值后换行。 |
| `buffer.insert(index, value)` | `null` | 在索引处插入文本。 |
| `buffer.clear()` | `null` | 清空缓冲区内容。 |
| `buffer.toString()` | `string` | 返回当前内容。 |
| `buffer.release()` | `null` | 释放缓冲区资源。 |
| `buffer.stringAndRelease()` | `string` | 返回内容后释放缓冲区。 |

## 构造函数

### `new StringBuffer([initialValue])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `initialValue` | `string` | No | 缓冲区初始文本。 |

**Returns**

`StringBuffer` — 新缓冲区。

**示例**

```javascript
var buffer = new StringBuffer("Hello");
return buffer.toString(); // "Hello"
```

## 方法

### `buffer.append(...values)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | Yes | 要追加的一个或多个值，以可变参数传入。 |

**Returns**

`null`。

**行为**

每个值转换为文本并按顺序追加。

**示例**

```javascript
var buffer = new StringBuffer();
buffer.append("A", 1);
return buffer.toString(); // "A1"
```

### `buffer.appendLine(...values)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | Yes | 要追加的一个或多个值，以可变参数传入。 |

**Returns**

`null`。

**行为**

追加值后追加换行。

**示例**

```javascript
var buffer = new StringBuffer();
buffer.appendLine("first");
buffer.append("second");
return buffer.toString();
```

### `buffer.insert(index, value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `index` | `number` | Yes | 插入文本的位置。 |
| `value` | `string` | Yes | 要插入的文本。 |

**Returns**

`null`。

**示例**

```javascript
var buffer = new StringBuffer("ac");
buffer.insert(1, "b");
return buffer.toString(); // "abc"
```

### `buffer.clear()`

**参数**

无。

**Returns**

`null`。

**行为**

清空内容但保持缓冲区可用，与 `release` 不同。

**示例**

```javascript
var buffer = new StringBuffer("old");
buffer.clear();
return buffer.toString(); // ""
```

### `buffer.toString()`

**参数**

无。

**Returns**

`string` — 当前内容。

**行为**

不释放缓冲区，因此之后仍可继续追加。

**示例**

```javascript
var buffer = new StringBuffer("value");
return buffer.toString(); // "value"
```

### `buffer.release()`

**参数**

无。

**Returns**

`null`。

**行为**

释放内部资源。累积文本不再需要时调用。

**示例**

```javascript
var buffer = new StringBuffer("temporary");
buffer.release();
return 0;
```

### `buffer.stringAndRelease()`

**参数**

无。

**Returns**

`string` — 当前内容。

**行为**

一步读取文本并释放缓冲区。通常是缓冲区上的最后一次调用。

**示例**

```javascript
var buffer = new StringBuffer("done");
var text = buffer.stringAndRelease();
return text; // "done"
```
