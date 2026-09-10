# CompiledBlock

可释放的已编译函数体块。

命名空间：`AuroraScript.Runtime`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompiledBlock` 由 `AuroraEngine.CompileBlock` 产生，保持轻量函数体。可通过开头的 import 使用指定域中已加载的用户模块或已启用扩展包；它不创建、注册或初始化运行时模块，不读取依赖源码，不保留依赖 AST 或编译缓存，也不支持 include。

该类型是可释放的，因为块编译会注册动态委托。宿主停止使用时应释放块。

## 导入与调用选择

导入需设置 [CompileBlockOptions.Domain](API-Host-CompileBlockOptions)，且该域来自同一引擎。路径复用 `ResolveAsync`；相对路径按代码块的 `BaseDirectory`、`SourceName` 解析。所有 import 必须位于普通语句之前，别名只读。

| 导出成员 | 调用方式 |
|---|---|
| native 函数、已启用扩展包方法 | 复用已有 CLR 入口与签名，类型兼容时直调；无法证明的参数仍走检查入口。 |
| const 基础值、const 闭包 | 绑定实际值或闭包，保留闭包所属模块和捕获环境。 |
| 普通可变成员 | 动态读取和调用，可见后续成员更新。 |
| 未导出成员 | 外部读取和成员调用返回 `null`，实参仍求值，隐藏函数体不执行。 |

普通 `null()` 仍报错。代码块自身不参与模块热补丁；依赖模块被替换/移除或已静态绑定的成员改变时，下一次调用报错并要求重新编译。入口校验不提供并发热更新事务。

## 快速参考

`CompiledBlock` 的最小用法。

```csharp
using var block = engine.CompileBlock("return value * 2;", ["value"]);
var result = block.Invoke(ScriptDatum.FromNumber(21));
```

## 方法

### `Invoke`

```csharp
ScriptDatum Invoke(params ScriptDatum[] arguments)
ScriptDatum Invoke(params ScriptObject[] arguments)
ScriptDatum Invoke(ScriptDomain domain)
ScriptDatum Invoke(ScriptDomain domain, params ScriptDatum[] arguments)
ScriptDatum Invoke(ScriptDomain domain, params ScriptObject[] arguments)
ScriptDatum Invoke(ScriptContext context, ReadOnlySpan<ScriptDatum> arguments)
```

调用已编译块。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `arguments` | `ScriptDatum[]` 或 `ScriptObject[]` | 否 | 与块参数名称匹配的位置参数。 |
| `domain` | `ScriptDomain` | 是 | 为调用提供全局变量和状态的域。域重载使用。 |
| `context` | `ScriptContext` | 是 | 显式脚本上下文。上下文重载使用。 |

**返回值**

返回 `ScriptDatum`。

**行为**

当块必须观察域全局变量或现有执行上下文时，传递域或上下文。带 import 的块使用编译时绑定的域，无域参数的 `Invoke()` 自动使用它；传入其他域会报错。不带 import 的块保留原有独立调用方式。

```csharp
using var block = engine.CompileBlock("return value * 2;", ["value"]);
var result = block.Invoke(ScriptDatum.FromNumber(21));
```

```csharp
using var domain = engine.CreateDomain();
using var block = engine.CompileBlock("return value + 1;", ["value"]);
var result = block.Invoke(domain, ScriptDatum.FromNumber(41));
```

```csharp
using var domain = engine.CreateDomain();
using var block = engine.CompileBlock("return value;", ["value"]);
var values = new[] { ScriptDatum.FromNumber(42) };
var result = block.Invoke(new ScriptContext(domain), values);
```

### `Dispose`

```csharp
void Dispose()
```

释放块编译期间注册的动态委托。

**参数**

无。

**返回值**

无。

**行为**

释放是确定性的；之后不要再调用块。释放只注销块自己的动态委托并解除导入引用，不注销依赖模块委托。使用块返回的闭包期间应保持块存活。

```csharp
using (var block = engine.CompileBlock("return 42;", Array.Empty<string>()))
{
    var result = block.Invoke();
}
```
