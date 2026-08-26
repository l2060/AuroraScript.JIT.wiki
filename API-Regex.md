# Regex

可复用的正则表达式值。

[脚本 API 参考](API-Script-Reference)

## 概述

`Regex` 创建已编译、可复用的正则表达式。可将实例传给 [`text.match`](API-String)、[`text.matchAll`](API-String) 或 [`text.replace`](API-String)，或在只需布尔结果时调用 `test`。

在循环外创建一次正则表达式，可避免每次迭代重复编译模式。

## 构造函数

### `new Regex(pattern, [flags])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `pattern` | `string` or `Regex` | 是 | 模式文本，或已有的 `Regex`。 |
| `flags` | `string` | 否 | 标志字符串，例如 `i` 表示不区分大小写，`g` 表示全局匹配。 |

**返回值**

`Regex` — 正则表达式。

**行为**

传入不带 flags 的已有 `Regex` 时，原样返回同一实例。

> [!IMPORTANT]
> `text.matchAll` 需要全局正则。若要匹配全部而非首个，请包含 `g` 标志。

**示例**

```javascript
var number = new Regex("^[0-9]+$");
return number.test("42"); // true
```

## 方法

### `regex.test(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `string` | 是 | 要测试的文本。 |

**返回值**

`boolean` — 正则是否匹配输入文本。

**示例**

```javascript
var word = new Regex("aurora", "i");
return word.test("AuroraScript"); // true
```
