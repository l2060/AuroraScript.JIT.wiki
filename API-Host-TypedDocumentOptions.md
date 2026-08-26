# TypedDocumentOptions

TDoc 序列化选项

命名空间：`AuroraScript.Runtime.Serialization`。种类：sealed record。适用于 **4.0.0**。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`TypedDocumentOptions` 控制 TDoc 格式化、类型名称输出和最大嵌套深度。它是不可变 record；使用对象初始化器创建，或使用 `with` 从现有选项派生。

## 快速参考

```csharp
// Given a configured AuroraEngine named engine:
var value = ScriptDatum.FromString("Aurora");
var options = new TypedDocumentOptions
{
    Indented = false,
    EmitTypeNames = true,
    MaxDepth = 64,
};

var text = TypedDocumentSerializer.Serialize(engine, value, options);
```

## 属性

### `Default`

```csharp
static readonly TypedDocumentOptions Default
```

默认选项。`Indented` 为 `true`，`EmitTypeNames` 为 `false`，`MaxDepth` 为 `128`。

**参数**

无。

**返回值**

默认 `TypedDocumentOptions` 实例。

**简单示例**

```csharp
// Given a configured AuroraEngine named engine:
// Given a ScriptDatum named value:
var text = TypedDocumentSerializer.Serialize(engine, value, TypedDocumentOptions.Default);
```

### `Indented`

```csharp
bool Indented
```

控制输出格式。默认为 `true`，使用四空格缩进、换行和尾随逗号；`false` 产生无格式空白的紧凑文本。

此选项不会更改字符串值。字符串内原有的回车、换行和换页符始终写为 `\r`、`\n` 和 `\f` 转义，以便读取时恢复精确值；它们不是紧凑格式引入的物理换行。

**参数**

无。

**返回值**

是否输出缩进文本。

**简单示例**

```csharp
// Given a configured AuroraEngine named engine:
var options = new TypedDocumentOptions { Indented = false };
var text = TypedDocumentSerializer.Serialize(engine, ScriptDatum.FromNumber(42), options);
// 42
```

### `EmitTypeNames`

```csharp
bool EmitTypeNames
```

控制是否在每个类型化值之前写入类型名称。默认为 `false`，仅输出无法从原始字面量唯一推断的类型名称。

设为 `true` 时，强制输出所有可用类型名称。无论此值如何，`StringBuffer`、`Date`、`Regex`、`Path`、`HashMap`、每个打包数组以及已注册的 CLR/CIL 类型都必须输出类型名称，因为它们的原始形状无法唯一确定类型。

**参数**

无。

**返回值**

是否输出所有可用类型名称。

**简单示例**

```csharp
// Given a configured AuroraEngine named engine:
var options = new TypedDocumentOptions
{
    Indented = false,
    EmitTypeNames = true,
};

var text = TypedDocumentSerializer.Serialize(engine, ScriptDatum.FromString("Aurora"), options);
// String "Aurora"
```

### `MaxDepth`

```csharp
int MaxDepth
```

限制读取和写入的嵌套值深度。默认为 `128`，必须大于零；零或负值在操作开始前抛出 `ArgumentOutOfRangeException`。

**参数**

无。

**返回值**

允许的最大嵌套值深度。

**简单示例**

```csharp
// Given a configured AuroraEngine named engine:
var options = new TypedDocumentOptions { MaxDepth = 32 };
var value = TypedDocumentSerializer.Deserialize(engine, "Array [1, 2]", options);
```

## 选择指南

人工维护的配置使用默认值；缓存或传输文本使用 `Indented = false`；审查、差异或显式数据契约使用 `EmitTypeNames = true`；对不受信任或深度嵌套的输入设置适合业务的较小 `MaxDepth`。

## 相关 API

- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
[TDoc 格式](Typed-Document)
