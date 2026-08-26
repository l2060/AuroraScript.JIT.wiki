# RuntimeOptionsBuilder

`EngineOptions.WithRuntime` 使用的可变构建器。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`EngineOptions.WithRuntime` 使用的可变构建器。

## 快速参考

```csharp
var options = EngineOptions.Default.WithRuntime(builder => builder.WithHotReload(true).WithStringPooling(StringPoolingStrategy.Intern));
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

### `StringPooling`

获取或设置字符串池化策略。

```csharp
StringPoolingStrategy StringPooling
```

**参数**

无。

**返回值**

返回 `StringPoolingStrategy`。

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

### `WithStringPooling`

设置 `StringPooling` 并返回此构建器以支持链式调用。

```csharp
RuntimeOptionsBuilder WithStringPooling(StringPoolingStrategy value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `StringPoolingStrategy` | 是 | 字符串池化策略的新值。 |

**返回值**

返回 `RuntimeOptionsBuilder`。
