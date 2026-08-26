# Boolean

布尔转换以及 `true` 与 `false` 常量。

[脚本 API 参考](API-Script-Reference)

## 概述

`Boolean` 使用 AuroraScript 真值规则转换值。它不是可变包装对象；结果始终是原始布尔值 `true` 或 `false`。

`Boolean` 可调用，因此 `Boolean(value)` 可直接转换值。

## 脚本语法

对原始布尔值使用小写字面量 `true` 与 `false`。它们通常比等价常量 `Boolean.true` 与 `Boolean.false` 更清晰。

```aurorascript
var enabled = true;
var disabled = false;
return enabled && !disabled; // true
```

仅在值需要 AuroraScript 真值转换时使用 `Boolean(value)` 或 `Boolean.valueOf(value)`。内置缺失值是单独的 `null` 字面量；见[特殊值](API-Special-Values#null)。

## 构造函数

### `Boolean([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | No | 要转换的值。 |

**Returns**

`boolean` — 该值的真值。

**示例**

```javascript
return Boolean("text"); // true
```

## 常量

| Constant | Type | 说明 |
| --- | --- | --- |
| `Boolean.true` | `boolean` | 布尔真常量。 |
| `Boolean.false` | `boolean` | 布尔假常量。 |

**示例**

```javascript
return Boolean.true && !Boolean.false; // true
```

## 方法

### `Boolean.valueOf(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要转换的值。 |

**Returns**

`boolean` — 该值的真值。

**示例**

```javascript
return Boolean.valueOf(0); // false
```

### `value.toString()`

**参数**

无。

**Returns**

`string` — `"true"` 或 `"false"`。

**示例**

```javascript
return Boolean(true).toString(); // "true"
```
