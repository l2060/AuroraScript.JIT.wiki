# Boolean

> 布尔转换与常量
>
> Boolean conversion and constants

[脚本 API 目录](API-Script-Reference)

> [Script API Directory](API-Script-Reference)

## 概述

> Overview

`Boolean` 按 AuroraScript 的真值规则转换值。它不是可变包装对象；结果始终是基础布尔值 `true` 或 `false`。

> `Boolean` converts values using AuroraScript truthiness. It is not a mutable wrapper object; the result is always the primitive Boolean `true` or `false`.

### `Boolean([value])`

**Parameters:**

- `value`  
  可选待转换值。  
  > Optional value to convert.

**Returns**

布尔结果。
> Boolean result.

```javascript
return Boolean("text"); // true
```

### `Boolean.valueOf(value)`

**Parameters:**

- `value`  
  待转换值。  
  > Value to convert.

**Returns**

布尔结果。
> Boolean result.

```javascript
return Boolean.valueOf(0); // false
```

### `Boolean.true`

**Returns**

布尔真常量。
> Boolean true constant.

```javascript
return Boolean.true;
```

### `Boolean.false`

**Returns**

布尔假常量。
> Boolean false constant.

```javascript
return Boolean.false;
```

### `value.toString()`

**Parameters:**

- 无。
  > None.

**Returns**

`"true"` 或 `"false"`。
> `"true"` or `"false"`.

```javascript
return Boolean(true).toString(); // "true"
```
