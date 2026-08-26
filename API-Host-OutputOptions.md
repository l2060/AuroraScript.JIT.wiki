# OutputOptions

持久化输出设置

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`OutputOptions` 在需要可持久化程序集或输出级设置时使用。通过 `EngineOptions.WithOutput` 进行配置；`Persistence` 需要 `net9.0` 或更高版本。

## 属性

### `Default`

```csharp
static readonly OutputOptions Default
```

**返回值**

默认输出设置。

```csharp
var output = OutputOptions.Default;
```

### `AssemblyFile`

在 Persistence 模式下生成的脚本程序集的目标路径。

```csharp
string AssemblyFile
```

`Persistence` 模式下生成程序集的目标路径。

**返回值**

返回 `string`。

```csharp
var options = EngineOptions.Default.WithOutput(builder =>
    builder.AssemblyFile = "generated/AuroraScripts.dll");
```

### `EnableConfused`

```csharp
bool EnableConfused
```

控制输出混淆相关开关。

**返回值**

返回 `bool`。

```csharp
var options = EngineOptions.Default.WithOutput(builder =>
    builder.Confused = false);
```
