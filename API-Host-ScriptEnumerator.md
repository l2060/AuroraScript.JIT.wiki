# ScriptEnumerator

由 `ScriptObject` 和 `ScriptArray` 枚举 API 返回的枚举器。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

由 `ScriptObject` 和 `ScriptArray` 枚举 API 返回的枚举器。

## 快速参考

`ScriptEnumerator` 的最小用法。

```csharp
var values = new ScriptArray();
values.Push(ScriptDatum.FromNumber(42));

var iterator = values.GetEnumerator();
while (iterator.NextValue(out var item))
{
    Console.WriteLine(item.Number);
}
```

## 构造函数

### `ScriptEnumerator(ScriptArray array)`

创建 `ScriptEnumerator` 实例。

```csharp
ScriptEnumerator(ScriptArray array)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `array` | `ScriptArray` | 是 | 由新实例复制或枚举的源数组或 span。 |

**返回值**

新的 `ScriptEnumerator` 实例。

### `ScriptEnumerator(ScriptDatum[] items)`

创建 `ScriptEnumerator` 实例。

```csharp
ScriptEnumerator(ScriptDatum[] items)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `items` | `ScriptDatum[]` | 是 | 复制到枚举器中的项。 |

**返回值**

新的 `ScriptEnumerator` 实例。

### `ScriptEnumerator(List<ScriptDatum> items)`

创建 `ScriptEnumerator` 实例。

```csharp
ScriptEnumerator(List<ScriptDatum> items)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `items` | `List<ScriptDatum>` | 是 | 复制到枚举器中的项。 |

**返回值**

新的 `ScriptEnumerator` 实例。

## 方法

### `FromString`

```csharp
static ScriptEnumerator FromString(string value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `string` | 是 | 其字符由枚举器暴露的字符串。 |

**返回值**

返回 `ScriptEnumerator`。

### `Value`

```csharp
ScriptDatum Value()
```

**参数**

无。

**返回值**

返回 `ScriptDatum`。

### `NextValue`

```csharp
bool NextValue(out ScriptDatum data)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `data` | `ScriptDatum` | 是 | 签名所需的 `ScriptDatum` 参数。 |

**返回值**

返回 `bool`。

### `HasValue`

```csharp
bool HasValue()
```

**参数**

无。

**返回值**

返回 `bool`。

### `Next`

```csharp
void Next()
```

**参数**

无。

**返回值**

无。

### `Reset`

```csharp
void Reset()
```

**参数**

无。

**返回值**

无。
