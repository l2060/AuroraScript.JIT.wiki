# RuntimeOptions

脚本执行时使用的运行时设置

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`RuntimeOptions` 是不可变的 `EngineOptions.Runtime` 快照。通过 `EngineOptions.WithRuntime` 和 `RuntimeOptionsBuilder` 进行配置。

## 属性

### `Default`

```csharp
static readonly RuntimeOptions Default
```

**参数**

无。

**返回值**

返回 `RuntimeOptions`。

**示例**

```csharp
var value = RuntimeOptions.Default;
```

### `EnableHotReload`

```csharp
bool EnableHotReload
```

**参数**

无。

**返回值**

返回 `bool`。

### `JsonSerializer`

```csharp
ScriptJsonSerializer JsonSerializer
```

**参数**

无。

**返回值**

返回 `ScriptJsonSerializer`。

### `DateTimeFormat`

```csharp
string DateTimeFormat
```

**参数**

无。

**返回值**

返回 `string`。

### `ConsoleStdOut`

```csharp
TextWriter ConsoleStdOut
```

**参数**

无。

**返回值**

返回 `TextWriter`。

### `ConsoleErrorOut`

```csharp
TextWriter ConsoleErrorOut
```

**参数**

无。

**返回值**

返回 `TextWriter`。

### `StringPooling`

```csharp
StringPoolingStrategy StringPooling
```

**参数**

无。

**返回值**

返回 `StringPoolingStrategy`。
