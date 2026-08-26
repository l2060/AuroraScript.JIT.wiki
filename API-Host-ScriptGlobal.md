# ScriptGlobal

单个域的全局对象

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ScriptGlobal` 是向脚本暴露值、委托和对象的主要入口点。`Define` 设置可写性与可枚举性；`SetPropertyValue` 更新现有或动态全局成员。

每个运行时全局还暴露内置脚本方法 `global.getModule(moduleName)`，记录在[脚本全局 API](API-global) 中。它按显式 `@module` 名称搜索已加载模块，而不会向基于路径的注册表添加名称键。此内置方法不会向 `ScriptGlobal` 添加公开 CLR 方法；宿主代码应继续使用 `ScriptDomain.GetModule`。

## 属性

### `Engine`

```csharp
AuroraEngine Engine
```

**返回值**

所属的 `AuroraEngine`。

```csharp
// Given a configured AuroraEngine named engine:
var global = engine.NewEnvironment();
Console.WriteLine(ReferenceEquals(global.Engine, engine));
```

## 方法

### `Define`

在全局对象上定义宿主值、`ScriptDatum`、`ScriptObject` 或委托。

```csharp
void Define(string key, object value, bool writeable = true, bool enumerable = true)
```

```csharp
void Define(string key, ScriptDatum value, bool writeable = true, bool enumerable = true)
```

```csharp
void Define(string key, ScriptObject value, bool writeable = true, bool enumerable = true)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `key` | `string` | 是 | 脚本名称。 |
| `value` | `object / ScriptDatum / ScriptObject` | 是 | CLR 对象、`ScriptObject` 或 `ScriptDatum`。 |
| `writeable` | `bool` | 否 | 脚本是否可写入。 |
| `enumerable` | `bool` | 否 | 是否参与枚举。 |

**返回值**

无。

```csharp
// Given a configured AuroraEngine named engine:
var global = engine.NewEnvironment();
global.Define("HOST_ADD", (Func<int, int, int>)((left, right) => left + right));
global.Define("BUILD", ScriptDatum.FromNumber(4), writeable: false, enumerable: true);
```

### `SetPropertyValue`

```csharp
void SetPropertyValue(string key, object value)
```

```csharp
void SetPropertyValue(string key, ScriptObject value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `key` | `string` | 是 | 要更新的全局名称。 |
| `value` | `object / ScriptObject` | 是 | CLR 对象或 `ScriptObject`。 |

**返回值**

无。

```csharp
// Given a configured AuroraEngine named engine:
var global = engine.NewEnvironment();
global.SetPropertyValue("REQUEST_ID", "r-42");
```

当脚本需要静态诊断和补全时，应创建 `@global();` 声明文件，而不是在脚本中重新定义宿主全局。
