# UInt16Array

Fixed-length packed array of unsigned 16-bit integers.

[Script API Reference](API-Script-Reference)

`new UInt16Array(length)` uses contiguous `ushort` storage initialized to zero. It is useful for character codes, identifier tables, and non-negative mid-range counters. The length is fixed and `push`/`pop` are unavailable.

## Overview

`UInt16Array` is a primitive-backed array for compact unsigned short data such as character codes, identifier tables, and mid-range counters. Elements live in contiguous native storage, so the array avoids the per-element object allocation of a general `Array`.

The length is fixed at construction. `push`, `pop`, and element deletion are unavailable; elements are read and written through numeric indexes.

```javascript
var codes = new UInt16Array(2);
codes[0] = 65;
return codes[0]; // 65
```

> [!WARNING]
> Indexing outside `0` to `length - 1` raises a runtime error. Validate computed indexes before reading or writing.

Use `Int16Array` when values must be signed, or `Array` when the element type must vary or the collection has to grow.

## Constructors

### `new UInt16Array([length])`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `length` | `number` | No | Non-negative element count. Omitting it creates an empty array. |

**Returns**

`UInt16Array` — a fixed-length array whose elements start at `0`.

**Example**

```javascript
var codes = new UInt16Array(4);
return codes[3]; // 0
```

## Properties

### `values.length`

**Returns**

`number` — the fixed element count.

**Behavior**

Read-only. The value never changes for a given instance.

**Example**

```javascript
return new UInt16Array(8).length; // 8
```

## Methods

### `values.fill([value])`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | `number` | No | Value written to every element. Defaults to `0`. |

**Returns**

`UInt16Array` — this array, so calls can be chained.

**Behavior**

The value is converted to an unsigned 16-bit integer before it is stored, and every element is overwritten in place.

**Example**

```javascript
var codes = new UInt16Array(3);
codes.fill(32);
return codes[2]; // 32
```
