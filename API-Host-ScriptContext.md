# ScriptContext

传递给高级 host 回调和已编译块调用的执行上下文。

命名空间：`AuroraScript.Runtime`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

传递给高级 host 回调和已编译块调用的执行上下文。

此类型主要用于自定义 CLR 回调和高级闭包调用。

## 快速参考

`ScriptContext` 的最小用法。

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();

var context = new ScriptContext(domain);
Console.WriteLine(context.Domain == domain); // True
```

## 构造函数

### `ScriptContext(ScriptDomain domain)`

创建 `ScriptContext` 实例。

```csharp
ScriptContext(ScriptDomain domain)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `domain` | `ScriptDomain` | 是 | 与上下文关联的执行域。 |

**返回值**

新的 `ScriptContext` 实例。

### `ScriptContext(ScriptDomain domain, ScriptObject userState)`

创建 `ScriptContext` 实例。

```csharp
ScriptContext(ScriptDomain domain, ScriptObject userState)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `domain` | `ScriptDomain` | 是 | 与上下文关联的执行域。 |
| `userState` | `ScriptObject` | 是 | 执行期间可用的可选 host 状态。 |

**返回值**

新的 `ScriptContext` 实例。

## 属性

### `Domain`

```csharp
ScriptDomain Domain
```

**参数**

无。

**返回值**

返回 `ScriptDomain`。

### `Engine`

```csharp
AuroraEngine Engine
```

**参数**

无。

**返回值**

返回 `AuroraEngine`。

### `Global`

```csharp
ScriptGlobal Global
```

**参数**

无。

**返回值**

返回 `ScriptGlobal`。

### `Module`

```csharp
ScriptModule Module
```

**参数**

无。

**返回值**

返回 `ScriptModule`。

### `UserState`

```csharp
ScriptObject UserState
```

**参数**

无。

**返回值**

返回 `ScriptObject`。

### `Target`

```csharp
ClosureFunction Target
```

**参数**

无。

**返回值**

返回 `ClosureFunction`。

### `Location`

```csharp
long Location
```

**参数**

无。

**返回值**

返回 `long`。

## 方法

### `With`

```csharp
ScriptContext With(ScriptModule module, ClosureFunction closure = null)
```

```csharp
ScriptContext With(ClosureFunction closure)
```

```csharp
ScriptContext With(ScriptModule module, ClosureFunction closure, ScriptObject userState)
```

- `ScriptContext With(ScriptModule module, ClosureFunction closure = null)`
- `ScriptContext With(ClosureFunction closure)`
- `ScriptContext With(ScriptModule module, ClosureFunction closure, ScriptObject userState)`

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `module` | `ScriptModule` | 视情况而定 | 要关联或执行的脚本模块。 |
| `closure` | `ClosureFunction` | 视情况而定 | 要调用的闭包函数。 |
| `userState` | `ScriptObject` | 视情况而定 | 与执行上下文关联的用户状态。 |

**返回值**

返回 `ScriptContext`。

### `CallStack`

```csharp
AuroraStackTrace[] CallStack()
```

**参数**

无。

**返回值**

返回 `AuroraStackTrace[]`。

### `StackTrace`

```csharp
List<AuroraStackTrace> StackTrace()
```

**参数**

无。

**返回值**

返回 `List<AuroraStackTrace>`。
