# Object

对象创建以及比较、复制、枚举与冻结工具。

[脚本 API 参考](API-Script-Reference)

## 概述

`Object` 创建普通对象，并提供比较、复制、枚举与冻结它们的实用辅助方法。普通对象请用 `{}` 字面量；对象必须派生自现有原型时使用构造函数。

`Object` 可调用，因此 `Object(prototype)` 与 `new Object(prototype)` 均产生对象。

## 对象字面量语法

花括号直接创建普通对象。属性可使用未加引号的标识符、带引号的字符串键，或数值、布尔、`null` 键。当标识符既是键又是现有变量名时，简写形式复制该变量的值。展开条目从另一对象复制可枚举属性。

```aurorascript
var name = "Aurora";
var profile = {
    name,
    "display-name": name,
    version: 4,
    ...{ enabled: true },
};

return profile["display-name"]; // "Aurora"
```

不支持 `{ [key]: value }` 这类计算属性名，也不支持对象字面量方法声明。请改用带引号的键或显式赋值函数值。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `Object([prototype])` | `object` | 创建空对象，或派生自所供对象的对象。 |
| `Object.equal$(left, right)` | `boolean` | 严格对象相等。 |
| `Object.equal(left, right)` | `boolean` | 受支持值的值相等。 |
| `Object.deepEqual(left, right)` | `boolean` | 深度结构相等。 |
| `Object.assign(target, ...sources)` | `object` | 将可枚举属性复制到目标对象。 |
| `Object.keys(value)` | `string[]` | 可枚举属性名。 |
| `Object.clone(value)` | `any` | 浅克隆。 |
| `Object.deepClone(value)` | `any` | 深克隆。 |
| `Object.extends(prototype)` | `null` | 创建扩展原型的对象。不推荐。 |
| `Object.freeze(value)` | `null` | 冻结对象以防止变更。 |
| `object.length` | `number` | 可枚举成员数量。 |
| `object.toString()` | `string` | 字符串表示。 |

## 构造函数

### `Object([prototype])`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `prototype` | `object` | No | 要派生自的对象。 |

**Returns**

`object` — 空对象，或派生自所供对象的对象。

**示例**

```javascript
var base = { kind: "base" };
var item = new Object(base);
return item.kind; // "base"
```

## 属性

### `object.length`

**Returns**

`number` — 可枚举成员数量。

**示例**

```javascript
return ({ first: 1, second: 2 }).length; // 2
```

## 方法

### `Object.equal$(left, right)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `left` | `any` | Yes | 比较的第一个值。 |
| `right` | `any` | Yes | 比较的第二个值。 |

**Returns**

`boolean` — 严格对象相等结果。

**示例**

```javascript
var value = {};
return Object.equal$(value, value); // true
```

### `Object.equal(left, right)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `left` | `any` | Yes | 比较的第一个值。 |
| `right` | `any` | Yes | 比较的第二个值。 |

**Returns**

`boolean` — 受支持值的值相等结果。

**示例**

```javascript
return Object.equal("aurora", "aurora"); // true
```

### `Object.deepEqual(left, right)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `left` | `any` | Yes | 比较的第一个值。 |
| `right` | `any` | Yes | 比较的第二个值。 |

**Returns**

`boolean` — 深度结构相等结果。

**示例**

```javascript
return Object.deepEqual({ id: 1 }, { id: 1 }); // true
```

### `Object.assign(target, ...sources)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `target` | `object` | Yes | 接收复制属性的对象。 |
| `sources` | `object` | Yes | 一个或多个源对象，以可变参数传入。 |

**Returns**

`object` — 同一 `target`。

**行为**

按顺序从每个源复制可枚举属性，因此较后的源会覆盖较前的。`target` 会被原地变更。

**示例**

```javascript
var target = { a: 1 };
Object.assign(target, { b: 2 });
return target.b; // 2
```

### `Object.keys(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `object` | Yes | 要枚举的对象。 |

**Returns**

`string[]` — 可枚举属性名。

**示例**

```javascript
return Object.keys({ left: 1, right: 2 }).length; // 2
```

### `Object.clone(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要浅克隆的值。 |

**Returns**

`any` — 顶层的副本。

**行为**

嵌套对象与原始对象共享，不会被复制。

**示例**

```javascript
var source = { nested: { value: 1 } };
var copy = Object.clone(source);
return copy.nested == source.nested; // true
```

### `Object.deepClone(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要深克隆的值。 |

**Returns**

`any` — 独立的深拷贝。

**示例**

```javascript
var source = { nested: { value: 1 } };
var copy = Object.deepClone(source);
copy.nested.value = 2;
return source.nested.value; // 1
```

### `Object.extends(prototype)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `prototype` | `object` | Yes | 要扩展的原型或对象。 |

**Returns**

`null`。

> [!CAUTION]
> 当前实现不会返回可用的派生对象。请勿在生产代码中使用 `Object.extends`；对象必须派生自另一对象时请使用 `Object(prototype)`。

**示例**

```javascript
var result = Object.extends({ kind: "base" });
return result; // do not rely on this result
```

### `Object.freeze(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `object` | Yes | 要冻结的对象。 |

**Returns**

`null`。

**行为**

阻止对象后续变更。共享配置完全初始化后应用。

**示例**

```javascript
var settings = { enabled: true };
Object.freeze(settings);
return settings.enabled; // true
```

### `object.toString()`

**参数**

无。

**Returns**

`string` — 对象的字符串表示。

**示例**

```javascript
return ({ name: "Aurora" }).toString();
```
