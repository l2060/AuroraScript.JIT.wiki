# Object

对象创建以及比较、复制、枚举和冻结工具。

[脚本 API 参考](API-Script-Reference)

## 概述

`Object` 创建普通对象，并提供用于比较、复制、枚举和冻结对象的实用辅助方法。普通对象请使用 `{}` 字面量；当对象必须从现有原型派生时，使用构造函数。

`Object` 可调用，因此 `Object(prototype)` 与 `new Object(prototype)` 均会生成对象。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `Object([prototype])` | `object` | 创建空对象，或从所提供对象派生的对象。 |
| `Object.equal$(left, right)` | `boolean` | 严格对象相等。 |
| `Object.equal(left, right)` | `boolean` | 受支持值的值相等。 |
| `Object.deepEqual(left, right)` | `boolean` | 深度结构相等。 |
| `Object.assign(target, ...sources)` | `object` | 将可枚举属性复制到目标对象。 |
| `Object.keys(value)` | `string[]` | 可枚举属性名。 |
| `Object.clone(value)` | `any` | 浅层克隆。 |
| `Object.deepClone(value)` | `any` | 深度克隆。 |
| `Object.extends(prototype)` | `null` | 创建扩展原型的对象。不推荐。 |
| `Object.freeze(value)` | `null` | 冻结对象以防止修改。 |
| `object.length` | `number` | 可枚举成员数量。 |
| `object.toString()` | `string` | 字符串表示。 |

## 构造函数

### `Object([prototype])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `prototype` | `object` | 否 | 要派生自的对象。 |

**返回值**

`object` — 空对象，或从所提供对象派生的对象。

**示例**

```javascript
var base = { kind: "base" };
var item = new Object(base);
return item.kind; // "base"
```

## 属性

### `object.length`

**返回值**

`number` — 可枚举成员数量。

**示例**

```javascript
return ({ first: 1, second: 2 }).length; // 2
```

## 方法

### `Object.equal$(left, right)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `left` | `any` | 是 | 比较中的第一个值。 |
| `right` | `any` | 是 | 比较中的第二个值。 |

**返回值**

`boolean` — 严格对象相等的结果。

**示例**

```javascript
var value = {};
return Object.equal$(value, value); // true
```

### `Object.equal(left, right)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `left` | `any` | 是 | 比较中的第一个值。 |
| `right` | `any` | 是 | 比较中的第二个值。 |

**返回值**

`boolean` — 受支持值的值相等结果。

**示例**

```javascript
return Object.equal("aurora", "aurora"); // true
```

### `Object.deepEqual(left, right)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `left` | `any` | 是 | 比较中的第一个值。 |
| `right` | `any` | 是 | 比较中的第二个值。 |

**返回值**

`boolean` — 深度结构相等的结果。

**示例**

```javascript
return Object.deepEqual({ id: 1 }, { id: 1 }); // true
```

### `Object.assign(target, ...sources)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `target` | `object` | 是 | 接收复制属性的对象。 |
| `sources` | `object` | 是 | 一个或多个源对象，以可变参数形式传入。 |

**返回值**

`object` — 同一个 `target`。

**行为**

按顺序从每个源复制可枚举属性，因此后一个源会覆盖前一个源。`target` 被原地修改。

**示例**

```javascript
var target = { a: 1 };
Object.assign(target, { b: 2 });
return target.b; // 2
```

### `Object.keys(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `object` | 是 | 要枚举的对象。 |

**返回值**

`string[]` — 可枚举属性名。

**示例**

```javascript
return Object.keys({ left: 1, right: 2 }).length; // 2
```

### `Object.clone(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要浅层克隆的值。 |

**返回值**

`any` — 顶层的副本。

**行为**

嵌套对象与原对象共享，不会被复制。

**示例**

```javascript
var source = { nested: { value: 1 } };
var copy = Object.clone(source);
return copy.nested == source.nested; // true
```

### `Object.deepClone(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要深度克隆的值。 |

**返回值**

`any` — 独立的深度副本。

**示例**

```javascript
var source = { nested: { value: 1 } };
var copy = Object.deepClone(source);
copy.nested.value = 2;
return source.nested.value; // 1
```

### `Object.extends(prototype)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `prototype` | `object` | 是 | 要扩展的原型或对象。 |

**返回值**

`null`。

> [!CAUTION]
> 当前实现不会返回可用的派生对象。请勿在生产代码中使用 `Object.extends`；当对象必须从另一对象派生时，请使用 `Object(prototype)`。

**示例**

```javascript
var result = Object.extends({ kind: "base" });
return result; // do not rely on this result
```

### `Object.freeze(value)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `object` | 是 | 要冻结的对象。 |

**返回值**

`null`。

**行为**

阻止对象后续被修改。在共享配置完全初始化后应用它。

**示例**

```javascript
var settings = { enabled: true };
Object.freeze(settings);
return settings.enabled; // true
```

### `object.toString()`

**参数**

无。

**返回值**

`string` — 对象的字符串表示。

**示例**

```javascript
return ({ name: "Aurora" }).toString();
```
