# TypedDocumentSerializer

静态 TDoc 文本序列化器

命名空间：`AuroraScript.Runtime.Serialization`。种类：static class。适用于 **4.0.0**。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`TypedDocumentSerializer` 是最小 host 文本 API：给定 `AuroraEngine`、`ScriptDatum` 或文本，直接序列化或反序列化 TDoc。

适用于一次性文本转换。复用引擎或读写文件/流时，请使用 [AuroraTypedDocument](API-Host-AuroraTypedDocument)。

## 快速参考

```csharp
using AuroraScript;
using AuroraScript.Runtime;
using AuroraScript.Runtime.Serialization;
using System;

var engine = new AuroraEngine(EngineOptions.Default);
var text = TypedDocumentSerializer.Serialize(engine, ScriptDatum.FromString("Aurora"));
var value = TypedDocumentSerializer.Deserialize(engine, text);

Console.WriteLine(value); // Aurora
```

## 方法

### `Serialize`

```csharp
static string Serialize(AuroraEngine engine, ScriptDatum value, TypedDocumentOptions options = null)
```

将单个 AuroraScript 值写为独立 TDoc 文本。

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `engine` | `AuroraEngine` | 是 | 用于日期格式化和 CLR/CIL 类型注册表的 AuroraScript 引擎。不能为 `null`。 |
| `value` | `ScriptDatum` | 是 | 要序列化的 AuroraScript 值。 |
| `options` | `TypedDocumentOptions` | 否 | 可选文本选项；`null` 时使用 `TypedDocumentOptions.Default`。 |

**返回值**

TDoc 文本。

#### 行为与异常

文本不含脚本 `tdoc` 标记；默认使用四空格缩进、尾随逗号，且仅输出无法从字面量推断的类型名称。
写入不可表示的运行时值不会因该值本身而失败：对象属性被省略；数组元素以及 `HashMap` 中不可表示的键或值条目变为 `null`；根值变为 `null`。这包括函数、代理、访问器属性、未注册的 CLR/CIL 对象、非有限 Number，以及先前见过的循环/共享引用。
`ScriptObject` 的可枚举原型属性写为扁平可见成员；读取时不恢复原型链。

**简单示例**

```csharp
// Given a configured AuroraEngine named engine:
var text = TypedDocumentSerializer.Serialize(
    engine,
    ScriptDatum.FromNumber(42.5),
    new TypedDocumentOptions { Indented = false });

Console.WriteLine(text); // 42.5
```

### `Deserialize`

```csharp
static ScriptDatum Deserialize(AuroraEngine engine, string text, TypedDocumentOptions options = null)
```

将独立 TDoc 文本读取为 `ScriptDatum`。根基本类型值保持其原始种类，而不是始终包装为 `ScriptObject`。

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `engine` | `AuroraEngine` | 是 | 用于日期格式化和 CLR/CIL 类型注册表的 AuroraScript 引擎。不能为 `null`。 |
| `text` | `string` | 是 | 要读取的完整 TDoc 文本。不能为 `null`。 |
| `options` | `TypedDocumentOptions` | 否 | 可选读取和诊断选项；`null` 时使用 `TypedDocumentOptions.Default`。 |

**返回值**

解析后的 `ScriptDatum`。

#### 行为与异常

文本只能包含一个根值；未知类型、无效类型形状、重复属性或超出深度限制会抛出 `TypedDocumentException`。
`Date` 字符串必须匹配引擎 `Runtime.DateTimeFormat`；CLR/CIL 别名必须已在当前引擎上注册。

## 行为

`EmitTypeNames` 默认为 `false`。默认情况下，当原始字面量能唯一推断时省略 `Object`、`Array`、`String`、`Number` 和 `Boolean`；打包数组和 CLR/CIL 类型始终保留类型名称。设为 `true` 可强制输出所有可用类型名称。

```csharp
// Given a configured AuroraEngine named engine:
var compact = TypedDocumentSerializer.Serialize(
    engine,
    ScriptDatum.FromString("Aurora"),
    new TypedDocumentOptions { Indented = false, EmitTypeNames = true });

Console.WriteLine(compact); // String "Aurora"
```

## 相关 API

- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
- [TypedDocumentException](API-Host-TypedDocumentException)
