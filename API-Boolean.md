# Boolean

Boolean conversion plus the `true` and `false` constants.

[Script API Reference](API-Script-Reference)

## Overview

`Boolean` converts values using AuroraScript truthiness. It is not a mutable wrapper object; the result is always the primitive Boolean `true` or `false`.

`Boolean` is callable, so `Boolean(value)` converts a value directly.

## Constructors

### `Boolean([value])`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | `any` | No | Value to convert. |

**Returns**

`boolean` — the truthiness of the value.

**Example**

```javascript
return Boolean("text"); // true
```

## Constants

| Constant | Type | Description |
| --- | --- | --- |
| `Boolean.true` | `boolean` | Boolean true constant. |
| `Boolean.false` | `boolean` | Boolean false constant. |

**Example**

```javascript
return Boolean.true && !Boolean.false; // true
```

## Methods

### `Boolean.valueOf(value)`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | `any` | Yes | Value to convert. |

**Returns**

`boolean` — the truthiness of the value.

**Example**

```javascript
return Boolean.valueOf(0); // false
```

### `value.toString()`

**Parameters**

None.

**Returns**

`string` — `"true"` or `"false"`.

**Example**

```javascript
return Boolean(true).toString(); // "true"
```
