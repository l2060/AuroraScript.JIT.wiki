# ClrSetterDelegate

宿主支持的动态属性 setter 委托形状。

命名空间：`AuroraScript.Runtime.Types`。类型：delegate。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ClrSetterDelegate` 在脚本写入宿主属性时接收当前 `ScriptContext`、目标对象和新值。通常与 [`ClrGetterDelegate`](API-Host-ClrGetterDelegate) 一起包装在 [`BondingAccessor`](API-Host-BondingAccessor) 中。

## 方法

### `Invoke`

```csharp
void Invoke(
    ScriptContext context,
    ScriptObject @object,
    ScriptDatum value)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `context` | `ScriptContext` | 是 | 当前脚本执行上下文。 |
| `object` | `ScriptObject` | 是 | 正在写入的对象。 |
| `value` | `ScriptDatum` | 是 | 新的属性值。 |

**返回值**

无。

## 参见

- [BondingAccessor](API-Host-BondingAccessor)
- [ClrGetterDelegate](API-Host-ClrGetterDelegate)
- [ScriptDatum.FromBondingAccessor](API-Host-ScriptDatum#frombondingaccessor)
