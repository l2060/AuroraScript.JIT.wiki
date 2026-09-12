# TDoc

用于 AuroraScript 值的类型化文档（Typed Document）解析与序列化 API。

[脚本 API 参考](API-Script-Reference) · [TDoc 格式](Typed-Document)

## 概述

`TDoc` 在 AuroraScript 内解析并生成 TDoc 文本。它保留 TDoc 支持的类型标识，而 [JSON](API-JSON) 面向通用 JSON 互操作，可能将这些类型简化为普通对象、数组或字符串。

`TDoc` 是基础设施 NativeType：`typeof TDoc` 为 `"type"`，`new TDoc()` 失败。全局对象为只读且不可枚举，适用于版本 **4.0.0**。`parse` / `stringify` 由 [脚本原生类型](Script-Native-Types) 生成；`stringify` 可选参数默认 `indented = false`、`emitTypes = false`。

`TDoc` 仅处理字符串与脚本值。文件和 `Stream` I/O 由 [.NET 宿主 API](API-Host-AuroraTypedDocument) 提供。

## 快速入门

```javascript
var document = 'Object { String name "Aurora", Int8Array scores [1, 2, 3] }';
var value = TDoc.parse(document);

var compact = TDoc.stringify(value, false);
return compact; // {name "Aurora",Int8Array scores [1,2,3,],}
```

可推断的 `Object` 和 `String` 类型名会从输出中省略，而 `Int8Array` 始终显式保留。

## 原生 `tdoc` 字面量

`tdoc` 是 `.as` 脚本中用于直接构造 TDoc 值的原生表达式前缀。它与 `TDoc.parse` 和 `TDoc.stringify` 不同：字面量在已编译脚本代码中产生运行时值，而这两个方法在文本与运行时值之间转换。

独立的 `.tdoc` 文档省略 `tdoc` 前缀，直接从根值开始。

### 语法

```aurorascript
func createProfile(user) {
    return tdoc Object {
        readonly String id $(user.id),
        name "Aurora",
        tags [String "system", Number 4],
    };
}
```

### 语法规则

- `tdoc` 为小写。根值可省略类型名，也可显式声明。
- 对象成员以空格分隔：可选 `readonly`、可选类型名、属性名，然后是值，例如 `readonly String id "u-1"`。不支持 `id: "u-1"` 形式。
- 值可以是 `null`、Boolean、Number、`Int64`、`UInt64`、引号字符串、数组、对象，或受支持的显式类型。无类型数值 token 是 `Number`；超过安全整数范围时写 `Int64 9007199254740993` 或 `UInt64 18446744073709551615`。
- 实现 [`INativeTypedDocument`](API-Host-INativeTypedDocument) 的宿主 NativeType 可写成 `tdoc Vec2 [3, 4]`、`tdoc Flag false`、`tdoc User "a,b"`。已注册的 CLR/CIL 别名必须通过 `$()` 提供，不能写成 `tdoc User { ... }`（那是 `RegisterCLRType` 路径，不是 NativeType）。
- `$()` 仅允许出现在值位置，且包含普通 AuroraScript 表达式。属性名和类型名不能动态计算。
- 该表达式返回普通 AuroraScript 值；不会生成 TDoc 文本。需要文本时请调用 `TDoc.stringify`。

### 示例

```aurorascript
func makeSettings(user) {
    var settings = tdoc Object {
        readonly String id $(user.id),
        enabled $(user.enabled),
        values [1, $(user.defaultValue), 3],
        Int64 token $(user.token),
    };
    return TDoc.stringify(settings, false);
}
```

### 不支持的形式

```aurorascript
tdoc Object { $(key) "value" }        // dynamic property name: invalid
tdoc $(typeName) { enabled true }     // dynamic type name: invalid
```

> [!NOTE]
> `TDoc.parse(text)` 和独立的 `.tdoc` 文件不接受 `tdoc` 前缀或 `$()`。原生脚本字面量与独立文档共享 TDoc 类型、`readonly` 和尾随逗号规则，但使用不同的解析入口。

## 方法

### `TDoc.parse(text)`

将独立的 TDoc 文档解析为 AuroraScript 值。根值可以是 `null`、Boolean、Number、String、`Int64`、`UInt64`、Array、Object，或任何受支持的显式类型。

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | 是 | 完整的 TDoc 文本。文档从其根值开始；不要添加脚本 `tdoc` 标记。 |

**返回值**

`any` — 对应的 AuroraScript 值。例如，`Int8Array` 变为紧凑数组，`Date` 变为 `Date`，已注册的 `User` 变为对应的 CLR/CIL 实例包装。

**行为**

- 文本只能包含一个根值。尾随内容、未知类型、无效类型形状和重复属性都会导致失败。
- 日期字符串必须匹配宿主配置的日期格式。
- 未注册的 CLR/CIL 类型永远不会被反射或自动加载。

> [!WARNING]
> 解析失败会抛出 `AuroraRuntimeException`，消息以 `TDoc.parse error:` 开头。

**示例**

```javascript
var config = TDoc.parse('Object { readonly String id "u-1", enabled true }');
return [config.id, config.enabled];
```

### `TDoc.stringify(value, [indented], [emitTypes])`

将 AuroraScript 值写为 TDoc 文本。默认输出为紧凑文本，且仅输出无法从字面量推断的类型名。

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | 是 | 要序列化的值。 |
| `indented` | `boolean` | 否 | 默认为 `false`。设为 `true` 可得到缩进文本。 |
| `emitTypes` | `boolean` | 否 | 默认为 `false`，会省略其字面量能唯一推断的 `Object`、`Array`、`String`、`Number` 和 `Boolean` 类型名。设为 `true` 可强制输出所有可用类型名。 |

**返回值**

`string` — TDoc 文本。

**行为**

- `Date`、`Regex`、`Path`、`HashMap`、`StringBuffer`、所有紧凑数组以及已注册的 CLR/CIL 类型，即使在默认 `emitTypes = false` 时也会保留类型名。
- `indented` 仅控制 TDoc 容器的空白。String 值内的换行仍保持为 `\r`、`\n` 或 `\f` 转义，无法通过此方式压缩。
- 函数、代理、访问器属性、未注册的 CLR/CIL 对象、非有限 Number，以及已见过的循环或共享引用会被跳过：对象属性被省略，数组元素变为 `null`，根值变为 `null`。
- 普通 `ScriptObject` 的可枚举原型属性会被扁平化为可见属性。不保留原型标识。

> [!NOTE]
> `TDoc.stringify error:` 报告无法安全继续的宿主配置或运行时失败，例如无效的日期格式。单独不可表示的值不会触发它。

**示例**

默认紧凑输出：

```javascript
var text = TDoc.stringify({ name: "Aurora", enabled: true });
return text.contains("\n"); // false
```

缩进输出：

```javascript
var text = TDoc.stringify({ name: "Aurora", enabled: true }, true);
return text.contains("\n"); // true
```

紧凑输出（含 Packed Array）：

```javascript
var bytes = new Int8Array(2);
bytes[0] = 1;
bytes[1] = 2;

var text = TDoc.stringify({ name: "Aurora", bytes: bytes }, false);
return text; // {name "Aurora",Int8Array bytes [1,2,],}
```

强制输出所有类型名：

```javascript
var text = TDoc.stringify({ name: "Aurora", enabled: true }, false, true);
return text; // Object {String name "Aurora",Boolean enabled true,}
```

## 在 TDoc 与 JSON 之间选择

| 需求 | 使用 |
| --- | --- |
| 与外部服务、浏览器或标准 JSON 工具互操作 | `JSON` |
| 保留 `Date`、紧凑数组、`Path`、`HashMap` 或已注册的 CLR/CIL 类型 | `TDoc` |
| 读写文件和流 | 宿主 `AuroraTypedDocument` |

## 相关 API

- [TDoc 格式指南](Typed-Document)
- [JSON](API-JSON)
- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
- [INativeTypedDocument](API-Host-INativeTypedDocument)
