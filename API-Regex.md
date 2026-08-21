# Regex

Reusable regular-expression value.

[Script API Reference](API-Script-Reference)

## Overview

`Regex` creates a compiled, reusable regular expression. Pass an instance to [`text.match`](API-String), [`text.matchAll`](API-String), or [`text.replace`](API-String), or call `test` when only a Boolean answer is needed.

Creating the regex once outside a loop avoids repeating the pattern work on every iteration.

## Constructors

### `new Regex(pattern, [flags])`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `pattern` | `string` or `Regex` | Yes | Pattern text, or an existing `Regex`. |
| `flags` | `string` | No | Flag string, such as `i` for case-insensitive or `g` for global. |

**Returns**

`Regex` — the regular expression.

**Behavior**

Passing an existing `Regex` without flags returns that same instance unchanged.

> [!IMPORTANT]
> `text.matchAll` needs a global regex. Include the `g` flag when you want every match rather than the first.

**Example**

```javascript
var number = new Regex("^[0-9]+$");
return number.test("42"); // true
```

## Methods

### `regex.test(value)`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | `string` | Yes | Text to test. |

**Returns**

`boolean` — whether the regex matches the input text.

**Example**

```javascript
var word = new Regex("aurora", "i");
return word.test("AuroraScript"); // true
```
