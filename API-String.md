# String

文本转换辅助方法与不可变字符串实例 API。

[脚本 API 参考](API-Script-Reference)

## 概述

AuroraScript 字符串是不可变值。每个实例方法都返回新文本或计算结果，从不修改原字符串。索引按 .NET UTF-16 代码单元计数。

`String` 可调用，因此 `String(value)` 可直接转换值，且始终产生原始 string 而非包装对象。`String(...)` 与 `new String(...)` 共用同一构造工厂。已证明的 string 接收者走原生 Core 直调；未知接收者保持动态分派。

## 脚本语法

在脚本中直接书写原始字符串。选择文本中不含其分隔符的引号形式；当部分结果来自表达式时使用模板字符串。

| 形式 | 示例 | 行为 |
| --- | --- | --- |
| 单引号字符串 | `'Aurora'` | 普通不可变字符串。 |
| 双引号字符串 | `"Aurora"` | 普通不可变字符串。 |
| 模板字符串 | `` Hello, ${name}! `` | 求值每个 `${expression}` 并将结果拼入字符串。 |

模板插值接受任意 AuroraScript 表达式，包括属性访问、调用、对象字面量与嵌套模板。表达式从左到右求值。

```aurorascript
var user = { name: "Aurora" };
var message = `Hello, ${user.name}! total=${20 + 22}`;
return message; // "Hello, Aurora! total=42"
```

引号与模板字符串识别标准控制转义 `\\a`、`\\b`、`\\f`、`\\n`、`\\r`、`\\t`、`\\v`、`\\0` 与 `\\\\`。当分隔符出现在其自身引号形式中时需转义。在模板中，`\\${` 写入字面量 `${` 而非开始插值。

### 块字符串

块字符串以 `|> ` 开始（标记后必须有一个空格）。每个续行可缩进，但必须以相同标记开头：

```aurorascript
var notice =
    |> first line
    |> second line
    ;
```

`|> ` 标记与续行标记前的缩进不是值的一部分；物理换行会保留。块字符串是普通字符串，不是模板：`${name}` 是字面文本，`\\n` 等转义不会被解码。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `String([value])` | `string` | 将值转换为 string。 |
| `String.valueOf(value)` | `string` | 将值转换为 string。 |
| `String.fromCharCode(charCode)` | `string` | 由字符码创建单字符 string。 |
| `String.compare(left, right)` | `number` | 比较两个 string 并返回顺序。 |
| `text.length` | `number` | UTF-16 代码单元数量。 |
| `text.contains(value)` | `boolean` | 报告是否包含子串。 |
| `text.indexOf(value)` | `number` | 子串首次出现的索引。 |
| `text.lastIndexOf(value)` | `number` | 子串最后出现的索引。 |
| `text.startsWith(value)` | `boolean` | 报告是否以前缀开头。 |
| `text.endsWith(value)` | `boolean` | 报告是否以后缀结尾。 |
| `text.substring(start, [end])` | `string` | 提取子串。 |
| `text.slice(start, [end])` | `string` | 提取切片。 |
| `text.split([separator])` | `array` | 将 string 拆分为 array。 |
| `text.match(pattern)` | `any` | 与 regex 或 pattern 匹配。 |
| `text.matchAll(pattern)` | `array` | 返回全部匹配。 |
| `text.replace(pattern, replacement)` | `string` | 替换匹配文本。 |
| `text.padLeft(width, padding)` | `string` | 左侧填充 string。 |
| `text.padRight(width, padding)` | `string` | 右侧填充 string。 |
| `text.trim()` | `string` | 修剪两端。 |
| `text.trimLeft()` | `string` | 修剪左端。 |
| `text.trimRight()` | `string` | 修剪右端。 |
| `text.charCodeAt(index)` | `number` | 索引处的字符码。 |
| `text.toLowerCase()` | `string` | 小写副本。 |
| `text.toUpperCase()` | `string` | 大写副本。 |
| `text.toString()` | `string` | 返回同一 string 值。 |

## 构造函数

### `String([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | No | 要转换的值。 |

**Returns**

`string` — 转换后的文本。

**行为**

缺失或无法转换为 string 的输入产生空 string。`new String(value)` 使用同一工厂，同样返回原始 string。

**示例**

```javascript
return String(42); // "42"
```

## 属性

### `text.length`

**Returns**

`number` — 以 UTF-16 代码单元计的 string 长度。

**示例**

```javascript
return "Aurora".length; // 6
```

## 方法

### `String.valueOf(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要转换的值。 |

**Returns**

`string` — 转换后的文本。

**示例**

```javascript
return String.valueOf(true); // "true"
```

### `String.fromCharCode(charCode)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `charCode` | `number` | Yes | UTF-16 字符码。已证明的调用使用原生 `int`。 |

**Returns**

`string` — 单字符 string，取该码的第一个 UTF-16 代码单元。

**示例**

```javascript
return String.fromCharCode(65); // "A"
```

### `String.compare(left, right)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `left` | `string` | Yes | 比较的第一个 string。 |
| `right` | `string` | Yes | 比较的第二个 string。 |

**Returns**

`number` — 只比较两个 string 的第一个 UTF-16 代码单元：`left` 排在前面时为负，相等为零，`right` 排在前面时为正。任一侧为空时返回 `1`。

**示例**

```javascript
return String.compare("a", "b") < 0; // true
```

### `text.contains(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | Yes | 要搜索的子串。 |

**Returns**

`boolean` — 是否包含该子串。

**示例**

```javascript
return "AuroraScript".contains("Script"); // true
```

### `text.indexOf(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | Yes | 要搜索的子串。 |

**Returns**

`number` — 首次匹配的索引，子串缺失时为 `-1`。

**示例**

```javascript
return "a-b-a".indexOf("a"); // 0
```

### `text.lastIndexOf(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | Yes | 要搜索的子串。 |

**Returns**

`number` — 最后匹配的索引，子串缺失时为 `-1`。

**示例**

```javascript
return "a-b-a".lastIndexOf("a"); // 4
```

### `text.startsWith(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | Yes | 要测试的前缀。 |

**Returns**

`boolean` — 是否以前缀开头。

**示例**

```javascript
return "AuroraScript".startsWith("Aurora"); // true
```

### `text.endsWith(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | Yes | 要测试的后缀。 |

**Returns**

`boolean` — 是否以后缀结尾。

**示例**

```javascript
return "AuroraScript".endsWith("Script"); // true
```

### `text.substring(start, [end])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `start` | `number` | Yes | 要复制的首个代码单元索引。 |
| `end` | `number` | No | 最后要复制的代码单元之后的索引。 |

**Returns**

`string` — 提取的子串。

**行为**

索引被钳制到 string 的有效范围；当 `start > end` 时运行时会交换两者。第二个参数是 **end**（不包含），不是长度。已证明的调用使用原生 `int` 索引。

**示例**

```javascript
return "Aurora".substring(0, 3); // "Aur"
```

### `text.slice(start, [end])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `start` | `number` | Yes | 要复制的首个代码单元索引。 |
| `end` | `number` | No | 最后要复制的代码单元之后的索引。 |

**Returns**

`string` — 提取的切片。第二个参数是 **end**，不是长度。已证明的调用使用原生 `int` 索引。

**示例**

```javascript
return "Aurora".slice(3); // "ora"
```

### `text.split([separator])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `separator` | `string` | No | 分隔各段的分隔符。 |

**Returns**

`array` — 得到的段。

**行为**

省略分隔符时返回仅含原文本一个元素的 array。

**示例**

```javascript
return "a,b,c".split(",").length; // 3
```

### `text.match(pattern)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `pattern` | `regex` or `string` | Yes | [Regex](API-Regex) 实例或模式 string。 |

**Returns**

`any` — 匹配结果，无匹配时为 `null`。

**示例**

```javascript
return "v42".match(new Regex("[0-9]+"));
```

### `text.matchAll(pattern)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `pattern` | `regex` or `string` | Yes | [Regex](API-Regex) 实例或模式 string。 |

**Returns**

`array` — string 中找到的全部匹配。

> [!IMPORTANT]
> 收集全部匹配需要全局 regex。请传入 `g` 标志，例如 `new Regex("[0-9]", "g")`。

**示例**

```javascript
return "a1b2".matchAll(new Regex("[0-9]", "g")).length; // 2
```

### `text.replace(pattern, replacement)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `pattern` | `string` or `regex` | Yes | 要匹配的字面文本或 [Regex](API-Regex) 实例。 |
| `replacement` | `string` or `StringReplaceCallback` | Yes | 替换文本，或为每次匹配产生替换的回调。 |

**Returns**

`string` — 匹配被替换后的新文本。

**行为**

全局 regex 替换全部匹配。string 模式使用字面文本匹配替换语义。

**示例**

```javascript
return "a-b".replace("-", ":"); // "a:b"
```

### `text.padLeft(width, padding)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `width` | `number` | Yes | 目标总长度。 |
| `padding` | `string` | Yes | 填充文本；使用其首个字符。 |

**Returns**

`string` — 填充后的文本。

**示例**

```javascript
return "7".padLeft(3, "0"); // "007"
```

### `text.padRight(width, padding)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `width` | `number` | Yes | 目标总长度。 |
| `padding` | `string` | Yes | 填充文本；使用其首个字符。 |

**Returns**

`string` — 填充后的文本。

**示例**

```javascript
return "7".padRight(3, "_"); // "7__"
```

### `text.trim()`

**参数**

无。

**Returns**

`string` — 去除首尾空白后的新文本。

**示例**

```javascript
return "  Aurora  ".trim(); // "Aurora"
```

### `text.trimLeft()`

**参数**

无。

**Returns**

`string` — 去除左侧空白后的新文本。

**示例**

```javascript
return "  Aurora".trimLeft(); // "Aurora"
```

### `text.trimRight()`

**参数**

无。

**Returns**

`string` — 去除尾部空白后的新文本。

**示例**

```javascript
return "Aurora  ".trimRight(); // "Aurora"
```

### `text.charCodeAt(index)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `index` | `number` | Yes | 从零开始的代码单元索引。 |

**Returns**

`number` — 该索引处的 UTF-16 代码单元。

**行为**

索引超出 string 范围时返回 `NaN` 而非抛出错误。

**示例**

```javascript
return "A".charCodeAt(0); // 65
```

### `text.toLowerCase()`

**参数**

无。

**Returns**

`string` — 小写副本。

**示例**

```javascript
return "Aurora".toLowerCase(); // "aurora"
```

### `text.toUpperCase()`

**参数**

无。

**Returns**

`string` — 大写副本。

**示例**

```javascript
return "Aurora".toUpperCase(); // "AURORA"
```

### `text.toString()`

**参数**

无。

**Returns**

`string` — 同一 string 值。

**示例**

```javascript
return "Aurora".toString(); // "Aurora"
```
