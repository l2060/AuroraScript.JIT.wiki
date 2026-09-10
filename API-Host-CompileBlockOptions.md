# CompileBlockOptions

编译轻量级脚本块的选项。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompileBlockOptions` 定义块的位置参数名称、虚拟源位置，以及导入已有模块时绑定的域。

> [!IMPORTANT]
> 块可在语句体开头导入指定域中已加载的用户模块或已启用扩展包；不能包含 `@module`、`@global()`、`include`、`export` 或 `declare`。它不会创建运行时模块或读取依赖源码。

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

名称不能为空、重复，也不能使用 `global`。导入别名为只读，不能与显式参数冲突；别名与显式参数总数最多 255。

```csharp
var options = new CompileBlockOptions { Parameters = ["left", "right"] };
```

### `SourceName`

```csharp
string SourceName
```

诊断中使用的虚拟源名称；与 `BaseDirectory` 共同确定解析相对 import 的代码块位置。

**参数**

无。

**返回值**

返回 `string`。

```csharp
var options = new CompileBlockOptions { SourceName = "rules/discount.as" };
```

### `Domain`

```csharp
ScriptDomain Domain
```

导入依赖所在的已初始化域，必须由同一引擎创建。使用 import 时必填，依赖必须已经加载；缺失依赖在编译时报告错误。带 import 的块固定绑定该域，`Invoke()` 自动使用它，不能改传其他域。

### `BaseDirectory`

```csharp
string BaseDirectory
```

相对导入的源根目录，默认使用引擎 Source Resolver 的根目录。相对路径从 `BaseDirectory` 与 `SourceName` 组合出的代码块位置解析，沿用普通模块的 `ResolveAsync`。

```csharp
// engine 已构建 lib.as，domain 已加载其中的导出成员。
using var block = engine.CompileBlock(
    "import lib from './lib'; return lib.calculate(value);",
    new CompileBlockOptions
    {
        Domain = domain,
        SourceName = "calculate.as",
        Parameters = ["value"]
    });
var result = block.Invoke(ScriptDatum.FromNumber(42));
```

调用选择、依赖更新及释放规则见 [CompiledBlock](API-Host-CompiledBlock)。
