# ScriptJsonSerializer

脚本值与 JSON 互序列化的基类序列化器。

命名空间：`AuroraScript.Runtime.Serialization`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

脚本值与 JSON 互序列化的基类序列化器。

## 快速参考

`ScriptJsonSerializer` 的最小用法。

```csharp
var serializer = ScriptJsonSerializer.Default;

var json = serializer.Serialize(ScriptDatum.FromNumber(42));
var value = serializer.Deserialize("{\"name\":\"Aurora\"}");

Console.WriteLine(json); // 42
```

## 属性

### `Default`

```csharp
static readonly ScriptJsonSerializer Default
```

**参数**

无。

**返回值**

返回 `ScriptJsonSerializer`。

```csharp
var serializer = ScriptJsonSerializer.Default;
```

## 方法

### `Serialize`

```csharp
string Serialize(ScriptDatum datum, EngineOptions options = null, bool indented = false)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `datum` | `ScriptDatum` | 是 | 要序列化的脚本 datum。 |
| `options` | `EngineOptions` | 否 | 控制此操作的配置。 |
| `indented` | `bool` | 否 | 是否生成缩进的 JSON。 |

**返回值**

返回 `string`。

### `Deserialize`

```csharp
ScriptObject Deserialize(string jsonText, EngineOptions options = null)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `jsonText` | `string` | 是 | 要序列化或反序列化的 JSON 文本。 |
| `options` | `EngineOptions` | 否 | 控制此操作的配置。 |

**返回值**

返回 `ScriptObject`。
