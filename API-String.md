# String

文本转换辅助方法以及不可变字符串实例 API。

[脚本 API 参考](API-Script-Reference)

## 概述

AuroraScript 字符串为不可变值。每个实例方法都返回新文本或计算结果，从不修改原字符串。索引按 .NET UTF-16 代码单元计数。

`String` 可调用，因此 `String(value)` 可直接转换值，且始终产生原始字符串而非包装对象。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `String([value])` | `string` | 将值转换为字符串。 |
| `String.valueOf(value)` | `string` | 将值转换为字符串。 |
| `String.fromCharCode(charCode)` | `string` | 根据字符码创建单字符字符串。 |
| `String.compare(left, right)` | `number` | 比较两个字符串并返回排序结果。 |
| `text.length` | `number` | UTF-16 代码单元数量。 |
| `text.contains(value)` | `boolean` | 报告是否包含子字符串。 |
| `text.indexOf(value)` | `number` | 子字符串的首次索引。 |
| `text.lastIndexOf(value)` | `number` | 子字符串的末次索引。 |
| `text.startsWith(value)` | `boolean` | 报告字符串是否以前缀开头。 |
| `text.endsWith(value)` | `boolean` | 报告字符串是否以后缀结尾。 |
| `text.substring(start, [end])` | `string` | 提取子字符串。 |
| `text.slice(start, [end])` | `string` | 提取切片。 |
| `text.split([separator])` | `array` | 将字符串拆分为数组。 |
| `text.match(pattern)` | `any` | 与正则或模式匹配。 |
| `text.matchAll(pattern)` | `array` | 返回所有匹配。 |
| `text.replace(pattern, replacement)` | `string` | 替换匹配文本。 |
| `text.padLeft(width, padding)` | `string` | 在左侧填充字符串。 |
| `text.padRight(width, padding)` | `string` | 在右侧填充字符串。 |
| `text.trim()` | `string` | 修剪两端。 |
| `text.trimLeft()` | `string` | 修剪左端。 |
| `text.trimRight()` | `string` | 修剪右端。 |
| `text.charCodeAt(index)` | `number` | 指定索引处的字符码。 |
| `text.toLowerCase()` | `string` | 小写副本。 |
| `text.toUpperCase()` | `string` | 大写副本。 |
| `text.toString()` | `string` | 返回相同的字符串值。 |

## 构造函数

### `String([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 否 | 要转换的值。 |

**返回值**

`string` — 转换后的文本。

**行为**

缺失或无法转换为字符串的输入会产生空字符串。

**示例**

```javascript
return String(42); // "42"
```

## 属性

### `text.length`

**返回值**

`number` — 以 UTF-16 代码单元计的字符串长度。

**示例**

```javascript
return "Aurora".length; // 6
```

## 方法

### `String.valueOf(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要转换的值。 |

**返回值**

`string` — 转换后的文本。

**示例**

```javascript
return String.valueOf(true); // "true"
```

### `String.fromCharCode(charCode)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `charCode` | `number` | 是 | UTF-16 字符码。 |

**返回值**

`string` — 单字符字符串。

**示例**

```javascript
return String.fromCharCode(65); // "A"
```

### `String.compare(left, right)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `left` | `string` | 是 | 比较中的第一个字符串。 |
| `right` | `string` | 是 | 比较中的第二个字符串。 |

**返回值**

`number` — `left` 排在前面时为负，字符串相等时为 0，`right` 排在前面时为正。

**示例**

```javascript
return String.compare("a", "b") < 0; // true
```

### `text.contains(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | 是 | 要搜索的子字符串。 |

**返回值**

`boolean` — 是否包含该子字符串。

**示例**

```javascript
return "AuroraScript".contains("Script"); // true
```

### `text.indexOf(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | 是 | 要搜索的子字符串。 |

**返回值**

`number` — 首次匹配的索引；子字符串不存在时为 `-1`。

**示例**

```javascript
return "a-b-a".indexOf("a"); // 0
```

### `text.lastIndexOf(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | 是 | 要搜索的子字符串。 |

**返回值**

`number` — 末次匹配的索引；子字符串不存在时为 `-1`。

**示例**

```javascript
return "a-b-a".lastIndexOf("a"); // 4
```

### `text.startsWith(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | 是 | 要测试的前缀。 |

**返回值**

`boolean` — 字符串是否以前缀开头。

**示例**

```javascript
return "AuroraScript".startsWith("Aurora"); // true
```

### `text.endsWith(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | 是 | 要测试的后缀。 |

**返回值**

`boolean` — 字符串是否以后缀结尾。

**示例**

```javascript
return "AuroraScript".endsWith("Script"); // true
```

### `text.substring(start, [end])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `start` | `number` | 是 | 要复制的首个代码单元的索引。 |
| `end` | `number` | 否 | 最后一个要复制代码单元之后的索引。 |

**返回值**

`string` — 提取的子字符串。

**行为**

索引会被限制在字符串的有效范围内；当 `start > end` 时，运行时会交换 `start` 与 `end`。

**示例**

```javascript
return "Aurora".substring(0, 3); // "Aur"
```

### `text.slice(start, [end])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `start` | `number` | 是 | 要复制的首个代码单元的索引。 |
| `end` | `number` | 否 | 最后一个要复制代码单元之后的索引。 |

**返回值**

`string` — 提取的切片。

**示例**

```javascript
return "Aurora".slice(3); // "ora"
```

### `text.split([separator])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `separator` | `string` | 否 | 分隔各段的定界符。 |

**返回值**

`array` — 得到的段。

**行为**

省略分隔符时，返回仅包含原文本作为唯一元素的数组。

**示例**

```javascript
return "a,b,c".split(",").length; // 3
```

### `text.match(pattern)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `pattern` | `regex` or `string` | 是 | [Regex](API-Regex) 实例或模式字符串。 |

**返回值**

`any` — 匹配结果；无匹配时为 `null`。

**示例**

```javascript
return "v42".match(new Regex("[0-9]+"));
```

### `text.matchAll(pattern)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `pattern` | `regex` or `string` | 是 | [Regex](API-Regex) 实例或模式字符串。 |

**返回值**

`array` — 字符串中的全部匹配。

> [!IMPORTANT]
> 收集所有匹配需要全局正则。请传入 `g` 标志，例如 `new Regex("[0-9]", "g")`。

**示例**

```javascript
return "a1b2".matchAll(new Regex("[0-9]", "g")).length; // 2
```

### `text.replace(pattern, replacement)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `pattern` | `string` or `regex` | 是 | 要匹配的文本字面量或 [Regex](API-Regex) 实例。 |
| `replacement` | `string` or `function` | 是 | 替换文本，或为每次匹配生成替换内容的回调。 |

**返回值**

`string` — 匹配已替换的新文本。

**行为**

全局正则会替换所有匹配。字符串模式使用字面量文本匹配替换语义。

**示例**

```javascript
return "a-b".replace("-", ":"); // "a:b"
```

### `text.padLeft(width, padding)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `width` | `number` | 是 | 目标总长度。 |
| `padding` | `string` | 是 | 填充文本；使用其首个字符。 |

**返回值**

`string` — 填充后的文本。

**示例**

```javascript
return "7".padLeft(3, "0"); // "007"
```

### `text.padRight(width, padding)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `width` | `number` | 是 | 目标总长度。 |
| `padding` | `string` | 是 | 填充文本；使用其首个字符。 |

**返回值**

`string` — 填充后的文本。

**示例**

```javascript
return "7".padRight(3, "_"); // "7__"
```

### `text.trim()`

**参数**

无。

**返回值**

`string` — 去除首尾空白后的新文本。

**示例**

```javascript
return "  Aurora  ".trim(); // "Aurora"
```

### `text.trimLeft()`

**参数**

无。

**返回值**

`string` — 去除首部空白后的新文本。

**示例**

```javascript
return "  Aurora".trimLeft(); // "Aurora"
```

### `text.trimRight()`

**参数**

无。

**返回值**

`string` — 去除尾部空白后的新文本。

**示例**

```javascript
return "Aurora  ".trimRight(); // "Aurora"
```

### `text.charCodeAt(index)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `index` | `number` | 是 | 从零开始的代码单元索引。 |

**返回值**

`number` — 该索引处的 UTF-16 代码单元。

**行为**

索引超出字符串范围时返回 `NaN`，不会抛出错误。

**示例**

```javascript
return "A".charCodeAt(0); // 65
```

### `text.toLowerCase()`

**参数**

无。

**返回值**

`string` — 小写副本。

**示例**

```javascript
return "Aurora".toLowerCase(); // "aurora"
```

### `text.toUpperCase()`

**参数**

无。

**返回值**

`string` — 大写副本。

**示例**

```javascript
return "Aurora".toUpperCase(); // "AURORA"
```

### `text.toString()`

**参数**

无。

**返回值**

`string` — 相同的字符串值。

**示例**

```javascript
return "Aurora".toString(); // "Aurora"
```
