# Boolean

布尔转换以及 `true` 与 `false` 常量。

[脚本 API 参考](API-Script-Reference)

## 概述

`Boolean` 使用 AuroraScript 的真值规则转换值。它不是可变包装对象；结果始终是原始布尔值 `true` 或 `false`。

`Boolean` 可调用，因此 `Boolean(value)` 可直接转换值。

## 构造函数

### `Boolean([value])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 否 | 要转换的值。 |

**返回值**

`boolean` — 该值的真值结果。

**示例**

```javascript
return Boolean("text"); // true
```

## 常量

| 常量 | Type | 说明 |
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

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要转换的值。 |

**返回值**

`boolean` — 该值的真值结果。

**示例**

```javascript
return Boolean.valueOf(0); // false
```

### `value.toString()`

**参数**

无。

**返回值**

`string` — `"true"` 或 `"false"`。

**示例**

```javascript
return Boolean(true).toString(); // "true"
```
