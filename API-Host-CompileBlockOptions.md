# CompileBlockOptions

编译轻量级脚本块的选项。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompileBlockOptions` 定义块的位置参数名称以及诊断中使用的虚拟源名称。

> [!IMPORTANT]
> 块仅接受语句体；不能包含 `@module`、`@global()`、`import`、`include`、`export` 或 `declare`。

## 快速参考

`CompileBlockOptions` 的最小用法。

```csharp
using var block = engine.CompileBlock("return left + right;", new CompileBlockOptions
{
    Parameters = ["left", "right"],
    SourceName = "rules/sum.as"
});
```

## 属性

### `Parameters`

```csharp
IReadOnlyList<string> Parameters
```

作为局部变量暴露的位置参数名称。

**参数**

无。

**返回值**

返回 `IReadOnlyList<string>`。

**行为**

名称不能为空、重复，也不能使用 `global`、`$args` 或 `$state`。

```csharp
var options = new CompileBlockOptions { Parameters = ["left", "right"] };
```

### `SourceName`

```csharp
string SourceName
```

诊断中使用的虚拟源名称。

**参数**

无。

**返回值**

返回 `string`。

```csharp
var options = new CompileBlockOptions { SourceName = "rules/discount.as" };
```
