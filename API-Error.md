# Error

Throwable script error value with a captured stack.

[Script API Reference](API-Script-Reference)

## Overview

`Error` creates values that can be `throw`n. The runtime keeps the message and the script call stack, which makes it the right way to report a condition the caller cannot continue past.

> [!TIP]
> Throw only for genuinely unrecoverable conditions. An expected "not found" outcome is usually better expressed as `null` or an agreed sentinel value.

## Constructors

### `new Error(message)`

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | `string` | Yes | Text describing the failure. |

**Returns**

`Error` — a throwable error value carrying the message and the captured script stack.

**Example**

```javascript
func requirePositive(value) {
    if (value <= 0) throw new Error("value must be positive");
    return value;
}

return requirePositive(3); // 3
```
