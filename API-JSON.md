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

格式错误的输入会触发运行时错误。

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
| `indented` | `boolean` | 否 | `true` 时输出缩进格式。 |

**返回值**

`string` — JSON 文本。

> [!WARNING]
> 循环引用无法序列化，会触发运行时错误。序列化前请打破循环。

**示例**

```javascript
var text = JSON.stringify({ name: "Aurora", values: [1, 2] }, true);
return text.contains("\n"); // true
```
