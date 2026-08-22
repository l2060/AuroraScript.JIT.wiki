# Regex

A reusable regular-expression value.

[Script API Reference](API-Script-Reference)

## Overview

`Regex` creates a compiled, reusable regular expression. Pass an instance to [`text.match`](API-String), [`text.matchAll`](API-String), or [`text.replace`](API-String), or call `test` when only a Boolean answer is needed.

Creating the regex once outside a loop avoids repeating the pattern work on every iteration.

## Regex Literal Syntax

Use a slash literal when the pattern and flags are fixed in the script. It produces the same `Regex` value that the constructor does.

```aurorascript
var identifier = /^[A-Z][A-Z0-9_]*$/i;
return identifier.test("aurora_4"); // true
```

The lexer recognizes `g`, `i`, `m`, `u`, and `y` as flags after a slash literal. Escape a slash that belongs to the pattern as `\\/`. A slash is treated as a regex literal only where a new expression can begin; after a value it is the division operator. Use `new Regex(pattern, flags)` when either part is computed at runtime.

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
