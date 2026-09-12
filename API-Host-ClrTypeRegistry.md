# ClrTypeRegistry

将脚本可见别名映射到 CLR 类型的宿主端注册表。

命名空间：`AuroraScript.Runtime.Interop`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClrTypeRegistry` 将脚本别名映射到 CLR 类型。注册会向脚本授予能力，因此仅注册经过审查的类型，并暴露最小合适的 [TypeAccess](API-Host-TypeAccess)。

一个引擎拥有一个注册表，可通过 `AuroraEngine.ClrRegistry` 访问。通过 `EngineOptions.WithRuntime` 调用 `RuntimeOptionsBuilder.RegisterCLRType` 配置的类型，会在创建引擎时加入该注册表。

> [!WARNING]
> 已注册的别名是交给引擎运行的每个脚本的能力。当脚本只需要其中之一时，优先使用 `TypeAccess.Constructor` 或 `TypeAccess.Static`，而非 `TypeAccess.All`。

## 快速参考

`ClrTypeRegistry` 的最小用法。

```csharp
engine.ClrRegistry.RegisterType(typeof(HostCalculator), "Calculator", TypeAccess.All);
```

## 方法

### `RegisterType`

```csharp
void RegisterType(Type type, string alias, TypeAccess access)
```

在脚本可见的别名下注册 CLR 类型。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `type` | `Type` | 是 | 要暴露的 CLR 类型。 |
| `alias` | `string` | 是 | 脚本可见别名。 |
| `access` | `TypeAccess` | 是 | 允许的构造函数和静态成员访问。 |

**返回值**

无。

```csharp
engine.ClrRegistry.RegisterType(typeof(HostCalculator), "Calculator", TypeAccess.All);
```

### `UnregisterType`

```csharp
bool UnregisterType(string alias)
```

按别名移除注册。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `alias` | `string` | 是 | 要移除的脚本别名。 |

**返回值**

移除注册时返回 `true`；否则返回 `false`。

```csharp
var removed = engine.ClrRegistry.UnregisterType("Calculator");
```

### `TryGetClrType`

```csharp
bool TryGetClrType(string alias, out ClrType descriptor)
```

查找别名对应的已注册描述符。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `alias` | `string` | 是 | 要查找的脚本别名。 |
| `descriptor` | `out ClrType` | 是 | 接收 [ClrType](API-Host-ClrType) 描述符。 |

**返回值**

存在注册时返回 `true`；否则返回 `false`。

```csharp
if (engine.ClrRegistry.TryGetClrType("Calculator", out var descriptor))
{
    Console.WriteLine(descriptor);
}
```

### `Dispose`

```csharp
void Dispose()
```

释放注册表生命周期资源。

**参数**

无。

**返回值**

无。

**行为**

注册表通常随所属引擎的生命周期管理；仅当宿主直接拥有注册表时才显式释放。

```csharp
engine.ClrRegistry.Dispose();
```

## 访问级别

[TypeAccess](API-Host-TypeAccess) 选择别名暴露哪些成员。实例成员仅来自成功构造或宿主注入的实例。

| 值 | 暴露内容 |
|---|---|
| `Constructor` | 仅构造函数。 |
| `Static` | 仅静态成员。 |
| `All` | 构造函数和静态成员。 |

```csharp
var options = EngineOptions.Default.WithRuntime(runtime =>
{
    runtime.RegisterCLRType<HostCalculator>("Calculator", TypeAccess.Constructor);
    runtime.RegisterCLRType<HostMath>("HostMath", TypeAccess.Static);
    runtime.RegisterCLRType<HostCalculator>("FullCalculator", TypeAccess.All);
});
var engine = new AuroraEngine(options);
```
