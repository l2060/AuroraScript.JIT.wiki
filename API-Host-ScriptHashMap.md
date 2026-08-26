# ScriptHashMap

host 可创建或检查的高性能运行时哈希映射。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

host 可创建或检查的高性能运行时哈希映射。

## 快速参考

`ScriptHashMap` 的最小用法。

```csharp
var map = new ScriptHashMap();
var key = ScriptDatum.FromString("answer");

map.Put(key, ScriptDatum.FromNumber(42));
Console.WriteLine(map.Get(key).Number); // 42
```

## 构造函数

### `ScriptHashMap()`

创建 `ScriptHashMap` 实例。

```csharp
ScriptHashMap()
```

**参数**

无。

**返回值**

新的 `ScriptHashMap` 实例。

### `ScriptHashMap(int capacity)`

创建 `ScriptHashMap` 实例。

```csharp
ScriptHashMap(int capacity)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `capacity` | `int` | 是 | 初始存储容量。 |

**返回值**

新的 `ScriptHashMap` 实例。

## 方法

### `Put`

```csharp
void Put(ScriptDatum key, ScriptDatum value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `ScriptDatum` | 是 | 要查找或存储的键。 |
| `value` | `ScriptDatum` | 是 | 与 `key` 关联的映射值。 |

**返回值**

无。

### `Get`

```csharp
ScriptDatum Get(ScriptDatum key)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `ScriptDatum` | 是 | 要查找或存储的键。 |

**返回值**

返回 `ScriptDatum`。

### `GetOrInsert`

```csharp
ScriptDatum GetOrInsert(ScriptDatum key, ScriptDatum value)
```

```csharp
ScriptDatum GetOrInsert(ScriptContext ctx, ScriptDatum key, ClosureFunction callback)
```

- `ScriptDatum GetOrInsert(ScriptDatum key, ScriptDatum value)`
- `ScriptDatum GetOrInsert(ScriptContext ctx, ScriptDatum key, ClosureFunction callback)`

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `ScriptDatum` | 是 | 要查找或存储的键。 |
| `value` | `ScriptDatum` | 视情况而定 | `key` 不存在时插入的值。 |
| `ctx` | `ScriptContext` | 视情况而定 | 当前脚本执行上下文。 |
| `callback` | `ClosureFunction` | 视情况而定 | 由运行时调用的回调。 |

**返回值**

返回 `ScriptDatum`。

### `Has`

```csharp
bool Has(ScriptDatum key)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `ScriptDatum` | 是 | 要查找或存储的键。 |

**返回值**

返回 `bool`。

### `Delete`

```csharp
ScriptDatum Delete(ScriptDatum key)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `ScriptDatum` | 是 | 要查找或存储的键。 |

**返回值**

返回 `ScriptDatum`。

### `Keys`

```csharp
ScriptDatum[] Keys()
```

**参数**

无。

**返回值**

返回 `ScriptDatum[]`。

### `Values`

```csharp
ScriptDatum[] Values()
```

**参数**

无。

**返回值**

返回 `ScriptDatum[]`。

### `Length`

```csharp
int Length()
```

**参数**

无。

**返回值**

返回 `int`。

### `Clear`

```csharp
void Clear()
```

**参数**

无。

**返回值**

无。
