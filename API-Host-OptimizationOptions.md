# OptimizationOptions

编译时优化开关

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`OptimizationOptions` 控制优化级别、同模块直接调用、模块常量内联以及脚本堆栈跟踪。通过 `EngineOptions.WithOptimization` 进行设置。

## 属性

### `Default`

```csharp
static readonly OptimizationOptions Default
```

**参数**

无。

**返回值**

返回 `OptimizationOptions`。

**示例**

```csharp
var value = OptimizationOptions.Default;
```

### `Level`

```csharp
OptimizeOptions Level
```

**参数**

无。

**返回值**

返回 `OptimizeOptions`。

### `EnableAutoModuleDirectCall`

```csharp
bool EnableAutoModuleDirectCall
```

**参数**

无。

**返回值**

返回 `bool`。

### `EnableModuleConstInlining`

```csharp
bool EnableModuleConstInlining
```

**参数**

无。

**返回值**

返回 `bool`。

### `StackTrace`

```csharp
bool StackTrace
```

**参数**

无。

**返回值**

返回 `bool`。
