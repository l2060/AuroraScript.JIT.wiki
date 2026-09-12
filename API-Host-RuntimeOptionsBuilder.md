# RuntimeOptionsBuilder

`EngineOptions.WithRuntime` 使用的可变构建器。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`EngineOptions.WithRuntime` 使用的可变构建器。

## 快速参考

```csharp
var options = EngineOptions.Default.WithRuntime(builder => builder.WithHotReload(true));
```

## 构造函数

### `RuntimeOptionsBuilder(RuntimeOptions options)`

从现有不可变选项初始化构建器。

```csharp
RuntimeOptionsBuilder(RuntimeOptions options)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `options` | `RuntimeOptions` | 是 | 复制到可变构建器中的选项。 |

**返回值**

新的构建器实例。

## 属性

### `HotReload`

获取或设置热重载行为。

```csharp
bool HotReload
```

**参数**

无。

**返回值**

返回 `bool`。

### `JsonSerializer`

获取或设置运行时 JSON 序列化器。

```csharp
ScriptJsonSerializer JsonSerializer
```

**参数**

无。

**返回值**

返回 `ScriptJsonSerializer`。

### `DateTimeFormat`

获取或设置运行时日期时间格式。

```csharp
string DateTimeFormat
```

**参数**

无。

**返回值**

返回 `string`。

### `ConsoleStdOut`

获取或设置标准输出写入器。

```csharp
TextWriter ConsoleStdOut
```

**参数**

无。

**返回值**

返回 `TextWriter`。

### `ConsoleErrorOut`

获取或设置错误输出写入器。

```csharp
TextWriter ConsoleErrorOut
```

**参数**

无。

**返回值**

返回 `TextWriter`。

## 方法

### `WithHotReload`

设置 `HotReload` 并返回此构建器以支持链式调用。

```csharp
RuntimeOptionsBuilder WithHotReload(bool value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `bool` | 是 | 热重载行为的新值。 |

**返回值**

返回 `RuntimeOptionsBuilder`。

### `WithJsonSerializer`

设置 `JsonSerializer` 并返回此构建器以支持链式调用。

```csharp
RuntimeOptionsBuilder WithJsonSerializer(ScriptJsonSerializer value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `ScriptJsonSerializer` | 是 | 运行时 JSON 序列化器的新值。 |

**返回值**

返回 `RuntimeOptionsBuilder`。

### `WithDateTimeFormat`

设置 `DateTimeFormat` 并返回此构建器以支持链式调用。

```csharp
RuntimeOptionsBuilder WithDateTimeFormat(string value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `string` | 是 | 运行时日期时间格式的新值。 |

**返回值**

返回 `RuntimeOptionsBuilder`。

### `WithConsoleStdOut`

设置 `ConsoleStdOut` 并返回此构建器以支持链式调用。

```csharp
RuntimeOptionsBuilder WithConsoleStdOut(TextWriter value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `TextWriter` | 是 | 标准输出写入器的新值。 |

**返回值**

返回 `RuntimeOptionsBuilder`。

### `WithConsoleErrorOut`

设置 `ConsoleErrorOut` 并返回此构建器以支持链式调用。

```csharp
RuntimeOptionsBuilder WithConsoleErrorOut(TextWriter value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `TextWriter` | 是 | 错误输出写入器的新值。 |

**返回值**

返回 `RuntimeOptionsBuilder`。

### `RegisterCLRType`

```csharp
RuntimeOptionsBuilder RegisterCLRType<T>(string alias = null, TypeAccess access = TypeAccess.All)
RuntimeOptionsBuilder RegisterCLRType(Type type, string alias = null, TypeAccess access = TypeAccess.All)
```

通过 `EngineOptions.WithRuntime` 配置脚本可见的 CLR 类型。引擎创建时应用注册，每个引擎拥有独立注册表。省略或传入空白别名时使用类型名，其他别名会去除首尾空白。重复别名抛出 `ArgumentException`，空类型抛出 `ArgumentNullException`。

配置形成独立快照，可在多个引擎间复用。后续 `WithRuntime` 调用会保留已有注册。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `T` | type parameter | 是 | 要暴露的 CLR 类型。泛型重载使用。 |
| `type` | `Type` | 是 | 要暴露的 CLR 类型。非泛型重载使用。 |
| `alias` | `string` | 否 | 类型的脚本可见名称。 |
| `access` | `TypeAccess` | 否 | 允许的构造函数与静态成员访问。默认为 `TypeAccess.All`。 |

**返回值**

当前 `RuntimeOptionsBuilder`，可继续链式配置。

**行为**

注册即向脚本授予能力，因此仅注册经过审查的类型，并暴露最小合适的 [TypeAccess](API-Host-TypeAccess)。

```csharp
var options = EngineOptions.Default.WithRuntime(runtime =>
    runtime.RegisterCLRType<HostCalculator>("Calculator", TypeAccess.All));
var engine = new AuroraEngine(options);
```
