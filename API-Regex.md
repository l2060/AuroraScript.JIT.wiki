# Regex

可复用的正则表达式值。

[脚本 API 参考](API-Script-Reference)

## 概述

`Regex` 创建已编译、可复用的正则表达式。将实例传给 [`text.match`](API-String)、[`text.matchAll`](API-String) 或 [`text.replace`](API-String)，或仅需布尔结果时调用 `test`。

在循环外创建一次正则可避免每次迭代重复模式工作。

## 正则字面量语法

当模式与标志在脚本中固定时使用斜杠字面量。它产生与构造函数相同的 `Regex` 值。

```aurorascript
var identifier = /^[A-Z][A-Z0-9_]*$/i;
return identifier.test("aurora_4"); // true
```

词法分析器在斜杠字面量后将 `g`、`i`、`m`、`u`、`y` 识别为标志。模式中属于模式的斜杠应转义为 `\\/`。斜杠仅在新表达式可开始的位置被当作正则字面量；在值之后它是除法运算符。当任一部分在运行时计算时使用 `new Regex(pattern, flags)`。

## 构造函数

### `new Regex(pattern, [flags])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `pattern` | `string` or `Regex` | Yes | 模式文本，或现有 `Regex`。 |
| `flags` | `string` | No | 标志字符串，例如 `i` 表示不区分大小写，`g` 表示全局。 |

**Returns**

`Regex` — 正则表达式。

**行为**

传入现有 `Regex` 且不带 flags 时，原样返回该实例。

> [!IMPORTANT]
> `text.matchAll` 需要全局正则。要匹配全部而非第一个时，请包含 `g` 标志。

**示例**

```javascript
var number = new Regex("^[0-9]+$");
return number.test("42"); // true
```

## 方法

### `regex.test(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | Yes | 要测试的文本。 |

**Returns**

`boolean` — 正则是否匹配输入文本。

**示例**

```javascript
var word = new Regex("aurora", "i");
return word.test("AuroraScript"); // true
```
