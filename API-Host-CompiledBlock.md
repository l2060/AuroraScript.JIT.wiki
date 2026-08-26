# CompiledBlock

可释放的已编译函数体块。

命名空间：`AuroraScript.Runtime`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`CompiledBlock` 由 `AuroraEngine.CompileBlock` 产生。它不进入模块系统，不支持 `import` 或 `include`，也不参与热补丁；适用于公式、过滤器和小型规则。

该类型是可释放的，因为块编译会注册动态委托。宿主停止使用时应释放块。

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

当块必须观察域全局变量或现有执行上下文时，传递域或上下文；无域参数的重载自行运行块。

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

释放是确定性的；之后不要再调用块。

```csharp
using (var block = engine.CompileBlock("return 42;", Array.Empty<string>()))
{
    var result = block.Invoke();
}
```
