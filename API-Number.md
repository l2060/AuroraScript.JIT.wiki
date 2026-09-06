# Number

数值转换、数值边界常量与解析辅助方法。

[脚本 API 参考](API-Script-Reference)

## 概述

`Number` 将值转换为 AuroraScript number，并暴露数值边界常量以及数值检测与解析器。无法转换的输入会产生 `NaN`。

`Number` 可调用也可用 `new`，因此 `Number(value)` 与 `new Number(value)` 使用同一转换，且始终产生原始 number 而非包装对象。

> [!IMPORTANT]
> `NaN` 不等于自身，因此 `value == Number.NaN` 永不为 `true`。请使用 `Number.isNaN(value)` 检测。

## 脚本语法

每个数值字面量都有一个运行时 kind。未加后缀且能放入 `Int32` 的整数局部按 `int` 存储。`1L` / `1UL` 是独立的 `int64` / `uint64` 值，`typeof` 分别为 `"int64"` / `"uint64"`，同类型算术环绕。需要 `NaN`、负零或浮点除法时写 `D` 后缀或与 `Number` 混合。详见 [int32 约束](Types-and-Strong-Typing#int32-约束与整数存储) 与 [int64 / uint64](Types-and-Strong-Typing#int64--uint64-精确整数)。

| 形式 | 示例 | 说明 |
| --- | --- | --- |
| 十进制整数或小数 | `42`, `3.1415` | 十进制字面量必须以数字开头。未加后缀且能放入 `Int32` 的整数按 `Int32` 推断。 |
| 十进制指数 | `6.02e23`, `1e-3` | 指数可用 `e` 或 `E`，可选符号。 |
| 十进制数字分隔符 | `100_00`, `1_000_000`, `1.25_0` | 分隔符提高可读性，不改变值。 |
| 十六进制整数 | `0xFFFF`, `0XCAFE` | 默认按整数分析：能放入 `Int32` 则为 `Int32`，否则为 `Int64`。`D` 是十六进制数字，不能当后缀。 |
| 类型后缀 | `10000D`, `1L`, `42I`, `1UL` | `D`/`d` 强制 `Number`（double）；`L`/`l` 强制 `int64`；`I`/`i` 强制 `Int32`；`U`/`u` 强制 `UInt32`；`UL`/`LU` 强制 `uint64`。 |

前导 `+` 或 `-` 是一元运算符，因此 `-42` 是有效脚本语法，尽管符号不是数值词法的一部分。

> [!NOTE]
> 分隔符必须位于十进制数字之间。`1_`、`1__0`、`1_.0` 等形式无效。十六进制字面量不支持分隔符，应写 `0x1F2E` 而非 `0x1_F2_E`。不支持二进制、八进制与 BigInt 字面量。`1.5L` 无效：`L`/`I`/`U`/`UL` 只能跟在整数字面量后面。超出 `int64`/`uint64` 范围的后缀字面量是编译错误。

对非有限值使用 `Number.NaN`、`Number.POSITIVE_INFINITY` 与 `Number.NEGATIVE_INFINITY`；它们是常量，不是数值字面量拼写。`Number.MIN_SAFE_INTEGER` 到 `Number.MAX_SAFE_INTEGER` 范围外的整数可能丢失精度。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `Number([value])` / `new Number([value])` | `number` | 将值转换为 number。 |
| `Number.MAX_VALUE` | `number` | 最大有限数。 |
| `Number.MIN_VALUE` | `number` | 最小正数。 |
| `Number.MAX_SAFE_INTEGER` | `number` | 可安全表示的最大整数。 |
| `Number.MIN_SAFE_INTEGER` | `number` | 可安全表示的最小整数。 |
| `Number.NaN` | `number` | 非数字常量。 |
| `Number.POSITIVE_INFINITY` | `number` | 正无穷。 |
| `Number.NEGATIVE_INFINITY` | `number` | 负无穷。 |
| `Number.valueOf([value])` | `number` | 将值转换为 number；失败或缺少参数时返回 `NaN`。 |
| `Number.isNaN(value)` | `boolean` | 报告值是否为 `NaN`。 |
| `Number.isInteger(value)` | `boolean` | 报告值是否为整数。 |
| `Number.isInfinity(value)` | `boolean` | 报告值是否为无穷。 |
| `Number.parseFloat(value)` | `number` | 解析浮点数。 |
| `Number.parseInt(value)` | `number` | 解析整数。 |
| `number.toString([radix])` | `string` | 将 number 格式化为文本。 |
| `int64.toString([radix])` | `string` | 精确 64 位十进制；`16` 为大写十六进制。 |
| `uint64.toString([radix])` | `string` | 精确 64 位十进制；`16` 为大写十六进制。 |

## 构造函数

### `Number([value])` / `new Number([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | No | 要转换的值。 |

**Returns**

`number` — 转换后的 number，转换失败时为 `NaN`。

**示例**

```javascript
return Number("42"); // 42
```

## 常量

所有 `Number` 常量均为只读 number。

| Constant | Type | 说明 |
| --- | --- | --- |
| `Number.MAX_VALUE` | `number` | 运行时能表示的最大有限数。 |
| `Number.MIN_VALUE` | `number` | 运行时能表示的最小正数。 |
| `Number.MAX_SAFE_INTEGER` | `number` | 可精确表示的最大整数。 |
| `Number.MIN_SAFE_INTEGER` | `number` | 可精确表示的最小整数。 |
| `Number.NaN` | `number` | 非数字常量。 |
| `Number.POSITIVE_INFINITY` | `number` | 正无穷。 |
| `Number.NEGATIVE_INFINITY` | `number` | 负无穷。 |

**示例**

```javascript
var withinSafeRange = Number.MAX_SAFE_INTEGER > 0 && Number.MIN_SAFE_INTEGER < 0;
var bounded = Number.NEGATIVE_INFINITY < Number.MIN_VALUE && Number.MAX_VALUE < Number.POSITIVE_INFINITY;
return withinSafeRange && bounded && Number.isNaN(Number.NaN); // true
```

## 方法

### `Number.valueOf([value])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | No | 要转换的值。 |

**Returns**

`number` — 转换结果；转换失败或缺少参数时为 `NaN`。

**示例**

```javascript
return Number.valueOf("42"); // 42
```

### `Number.isNaN(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | Yes | 要检查的值。 |

**Returns**

`boolean` — 值是否为 `NaN`。

**示例**

```javascript
return Number.isNaN(Number("not a number")); // true
```

### `Number.isInteger(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | Yes | 要检查的值。 |

**Returns**

`boolean` — 值是否为整数。

**示例**

```javascript
return Number.isInteger(42); // true
```

### `Number.isInfinity(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `number` | Yes | 要检查的值。 |

**Returns**

`boolean` — 值是否为正或负无穷。

**示例**

```javascript
return Number.isInfinity(Number.POSITIVE_INFINITY); // true
```

### `Number.parseFloat(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` or `number` | Yes | 要解析的文本或 number。 |

**Returns**

`number` — 解析后的浮点值，解析失败时为 `NaN`。

**示例**

```javascript
return Number.parseFloat("3.14"); // 3.14
```

### `Number.parseInt(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `string` or `number` | Yes | 要解析的文本或 number。 |

**Returns**

`number` — 解析后的整数，解析失败时为 `NaN`。

**示例**

```javascript
return Number.parseInt("42"); // 42
```

### `number.toString([radix])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `radix` | `number` | No | 格式化所用的进制。仅 `16` 选择十六进制。 |

**Returns**

`string` — 格式化后的 number。Number 使用当前区域性十进制；`radix == 16` 走历史 Int32 十六进制（大于 `Int32.MaxValue` 的 UInt32 仍走兼容路径）。

**示例**

```javascript
return (42).toString(); // "42"
```

### `int64.toString([radix])` / `uint64.toString([radix])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `radix` | `number` | No | 仅 `16` 选择十六进制；其它值仍为十进制。 |

**Returns**

`string` — 不变区域性十进制，或全部 64 位大写十六进制。不经 `Number`/`double`。

**示例**

```javascript
return (9223372036854775807L).toString(16); // "7FFFFFFFFFFFFFFF"
```
