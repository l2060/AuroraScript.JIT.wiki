# ScriptRegex

基于 `System.Text.RegularExpressions.Regex` 的脚本正则表达式包装器。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

基于 `System.Text.RegularExpressions.Regex` 的脚本正则表达式包装器。

## 快速参考

`ScriptRegex` 的最小用法。

```csharp
var regex = new ScriptRegex(
    new Regex("^\\d+$"),
    "");

var matched = regex.Test(ScriptDatum.FromString("42"));
Console.WriteLine(matched); // True
```

## 构造函数

### `ScriptRegex(Regex regex, string flags)`

创建 `ScriptRegex` 实例。

```csharp
ScriptRegex(Regex regex, string flags)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `regex` | `Regex` | 是 | 要包装的 CLR 正则表达式。 |
| `flags` | `string` | 是 | 正则表达式标志。 |

**返回值**

新的 `ScriptRegex` 实例。

## 方法

### `Test`

```csharp
bool Test(ScriptDatum value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ScriptDatum` | 是 | 转换为文本并与正则表达式匹配的脚本值。 |

**返回值**

返回 `bool`。

### `Match`

```csharp
ScriptObject Match(StringValue str)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `str` | `StringValue` | 是 | 签名所需的 `StringValue` 参数。 |

**返回值**

返回 `ScriptObject`。

### `MatchOfGlobal`

```csharp
ScriptObject MatchOfGlobal(StringValue str)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `str` | `StringValue` | 是 | 签名所需的 `StringValue` 参数。 |

**返回值**

返回 `ScriptObject`。

### `MatchAll`

```csharp
ScriptArray MatchAll(StringValue str)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `str` | `StringValue` | 是 | 签名所需的 `StringValue` 参数。 |

**返回值**

返回 `ScriptArray`。

### `HasFlag`

```csharp
bool HasFlag(string flag)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `flag` | `string` | 是 | 要检查或应用的标志。 |

**返回值**

返回 `bool`。
