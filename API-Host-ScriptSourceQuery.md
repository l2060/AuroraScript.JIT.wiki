# ScriptSourceQuery

`GetAllSourcesAsync` 使用的查询选项。

命名空间：`AuroraScript.Source`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`GetAllSourcesAsync` 使用的查询选项。

## 快速参考

`ScriptSourceQuery` 的最小用法。

```csharp
var query = new ScriptSourceQuery(".as", Encoding.UTF8);

Console.WriteLine(query.Extension); // .as
```

## 属性

### `Encoding`

```csharp
Encoding Encoding
```

**参数**

无。

**返回值**

新的 `ScriptSourceQuery` 实例。

### `Extension`

```csharp
string Extension
```

**参数**

无。

**返回值**

返回 `string`。

## 构造函数

### `ScriptSourceQuery(string extension, Encoding encoding = null)`

创建 `ScriptSourceQuery` 实例。

```csharp
ScriptSourceQuery(string extension, Encoding encoding = null)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `extension` | `string` | 是 | 解析操作使用的脚本文件扩展名。 |
| `encoding` | `Encoding` | 否 | 文本编码，或 `null` 使用默认值。 |

**返回值**

新的 `ScriptSourceQuery` 实例。
