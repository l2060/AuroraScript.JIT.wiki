# JSON

JSON 解析与序列化 API。

[脚本 API 参考](API-Script-Reference)

## 概述

`JSON` 在 AuroraScript 值与 JSON 文本之间转换。它是基础设施 NativeType：`typeof JSON` 为 `"type"`，`new JSON()` 失败。

支持普通对象、通用数组、紧凑数组、[HashMap](API-HashMap) 以及可序列化的原始值。

> [!TIP]
> `JSON` 面向标准互操作，可能将运行时类型简化为普通对象、数组或字符串。若需保留 AuroraScript 类型身份，请使用 [TDoc](API-TDoc)。

## 方法

### `JSON.parse(text)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | 是 | 有效的 JSON 文本。 |

**返回值**

`any` — 对应的 AuroraScript 值。

**行为**

格式错误的输入会触发运行时错误。落在 `Number.MAX_SAFE_INTEGER` 范围内的 JSON 整数成为 `Number`；更宽的精确整数成为 `int64` 或 `uint64`，以保留完整载荷。详见 [int64 / uint64](Types-and-Strong-Typing#int64--uint64-精确整数)。

**示例**

```javascript
var config = JSON.parse('{"name":"Aurora","enabled":true}');
return config.name; // "Aurora"
```

### `JSON.stringify(value, [indented])`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要序列化的值。 |
| `indented` | `boolean` | 否 | 默认为 `false`。`true` 时输出缩进格式。 |

**返回值**

`string` — JSON 文本。

NativeType 实例按运行时可枚举属性输出：包含 `[AuroraExport]` Native 字段和动态添加的可枚举属性，不包含 Native 方法。此行为不使用 `INativeTypedDocument` 的 TDoc 契约。

> [!WARNING]
> 循环引用无法序列化，会触发运行时错误。序列化前请打破循环。

**示例**

```javascript
var text = JSON.stringify({ name: "Aurora", values: [1, 2] }, true);
return text.contains("\n"); // true
```
