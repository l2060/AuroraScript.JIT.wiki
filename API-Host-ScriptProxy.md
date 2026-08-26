# ScriptProxy

将 get/set/delete 行为委托给脚本闭包处理程序的运行时代理对象。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

将 get/set/delete 行为委托给脚本闭包处理程序的运行时代理对象。

选项对象期望名为 get、set 或 unset 的脚本闭包。

## 快速参考

`ScriptProxy` 的最小用法。

```javascript
@module(MAIN);

export func run() {
    var target = { value: 42 };
    return new Proxy(target, {
        get: (obj, key) => obj[key]
    });
}
```

## 构造函数

### `ScriptProxy(ScriptObject target, ScriptObject options)`

创建 `ScriptProxy` 实例。

```csharp
ScriptProxy(ScriptObject target, ScriptObject options)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `target` | `ScriptObject` | 是 | 被拦截操作的对象。 |
| `options` | `ScriptObject` | 是 | 复制到新实例中的初始选项。 |

**返回值**

新的 `ScriptProxy` 实例。

## 方法

### `Define`

```csharp
void Define(string key, ScriptObject value, bool writeable = true, bool enumerable = true)
```

```csharp
void Define(string key, ScriptDatum value, bool writeable = true, bool enumerable = true)
```

- `void Define(string key, ScriptObject value, bool writeable = true, bool enumerable = true)`
- `void Define(string key, ScriptDatum value, bool writeable = true, bool enumerable = true)`

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `key` | `string` | 是 | 要查找或存储的键。 |
| `value` | `ScriptObject / ScriptDatum` | 是 | 要在代理上定义的属性值。 |
| `writeable` | `bool` | 否 | 签名所需的 `bool` 参数。 |
| `enumerable` | `bool` | 否 | 成员是否参与枚举。 |

**返回值**

无。
