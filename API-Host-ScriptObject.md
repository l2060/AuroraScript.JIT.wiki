# ScriptObject

用于 host 创建的对象、用户状态、全局变量、模块和运行时对象的基础动态对象类型。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`ScriptObject` 是用于 host 创建的值、用户状态、全局变量、模块和运行时对象的基础动态对象。属性操作具有不同的检索、赋值、删除、定义和复制语义。

## 快速参考

```csharp
var profile = new ScriptObject();
profile.Define("name", ScriptDatum.FromString("Aurora"));
var name = profile.GetPropertyValue("name");
```

## 构造函数

### `ScriptObject()`

创建空的动态对象。

```csharp
ScriptObject()
```

**参数**

无。

**返回值**

新的 `ScriptObject` 实例。

### `ScriptObject(ScriptObject prototype)`

创建使用指定原型的派生对象。该重载为 `protected internal`，主要供 `ScriptObject` 子类构造函数调用。

```csharp
protected internal ScriptObject(ScriptObject prototype)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `prototype` | `ScriptObject` | 是 | 用于继承属性查找的原型。 |

`[AuroraNativeType]` 含普通实例方法时，生成器会提供冻结的 `NativePrototype`，用户编写的构造函数必须调用 `base(NativePrototype)`。没有普通实例方法时不会生成该成员。


## 属性

### `Prototype`

获取用于继承属性查找的原型。

```csharp
ScriptObject Prototype
```

**参数**

无。

**返回值**

返回 `ScriptObject`。

### `IsFrozen`

指示是否已通过 `Frozen()` 禁用变更。

```csharp
bool IsFrozen
```

**参数**

无。

**返回值**

返回 `bool`。

### `Immutable`

指示对象是否不可变。

```csharp
bool Immutable
```

**参数**

无。

**返回值**

返回 `bool`。


## 方法

### `Frozen`

阻止后续对该对象的变更。

```csharp
void Frozen()
```

**参数**

无。

**返回值**

无。

### `GetPropertyValue`

检索由 `key` 标识的属性。

```csharp
ScriptObject GetPropertyValue(string key)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `string` | 是 | 要检索、赋值、删除或定义的属性名称。 |

**返回值**

返回 `ScriptObject`。

### `SetPropertyValue`

赋值对象类型的属性。

```csharp
void SetPropertyValue(string key, ScriptObject value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `string` | 是 | 要检索、赋值、删除或定义的属性名称。 |
| `value` | `ScriptObject` | 是 | 属性值。 |

**返回值**

无。

### `DeletePropertyValue`

删除由 `key` 标识的属性。

```csharp
bool DeletePropertyValue(string key)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `string` | 是 | 要检索、赋值、删除或定义的属性名称。 |

**返回值**

返回 `bool`。

### `Define`

定义自有属性及其可写性和可枚举性。

```csharp
void Define(string key, ScriptObject value, bool writeable = true, bool enumerable = true)
```

```csharp
void Define(string key, ScriptDatum value, bool writeable = true, bool enumerable = true)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `string` | 是 | 要检索、赋值、删除或定义的属性名称。 |
| `value` | `ScriptObject / ScriptDatum` | 是 | 属性值。 |
| `writeable` | `bool` | 否 | 定义后是否可赋值。 |
| `enumerable` | `bool` | 否 | 枚举时是否出现该属性。 |

**返回值**

无。

### `CopyProperties`

将此对象的属性复制到 `target`。

```csharp
void CopyProperties(ScriptObject target, bool force = false, bool enumerableOnly = false)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `target` | `ScriptObject` | 是 | 接收复制属性的目标对象。 |
| `force` | `bool` | 否 | 是否可覆盖目标上已有的属性。 |
| `enumerableOnly` | `bool` | 否 | 是否仅复制可枚举属性。 |

**返回值**

无。

### `CopyPropertysFrom`

将另一对象的属性复制到此对象。

```csharp
void CopyPropertysFrom(ScriptObject scriptObject, bool force = false)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `scriptObject` | `ScriptObject` | 是 | 复制其属性的源对象。 |
| `force` | `bool` | 否 | 是否可覆盖目标上已有的属性。 |

**返回值**

无。

### `CopyEnumerablePropertysFrom`

将另一对象的可枚举属性复制到此对象。

```csharp
void CopyEnumerablePropertysFrom(ScriptObject scriptObject, bool force = false)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `scriptObject` | `ScriptObject` | 是 | 复制其属性的源对象。 |
| `force` | `bool` | 否 | 是否可覆盖目标上已有的属性。 |

**返回值**

无。

### `DeepClone`

创建此对象的深克隆。

```csharp
ScriptObject DeepClone()
```

**参数**

无。

**返回值**

返回 `ScriptObject`。

### `EnumerationKeys`

返回可枚举的属性键。

```csharp
List<string> EnumerationKeys()
```

**参数**

无。

**返回值**

返回 `List<string>`。

### `GetEnumerator`

创建遍历此对象的枚举器。

```csharp
ScriptEnumerator GetEnumerator()
```

**参数**

无。

**返回值**

返回 `ScriptEnumerator`。

### `IsTrue`

返回此对象的脚本真值性。

```csharp
bool IsTrue()
```

**参数**

无。

**返回值**

返回 `bool`。
