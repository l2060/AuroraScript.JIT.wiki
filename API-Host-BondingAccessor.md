# BondingAccessor

把可选原生 getter 和 setter 包装成脚本属性访问器。

命名空间：`AuroraScript.Runtime.Types`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`BondingAccessor` 保存脚本属性读取和写入时调用的 CLR 委托。getter 或 setter 可以为 `null`，分别表示只写或只读属性。通常通过 `ScriptDatum.FromBondingAccessor` 创建对应 datum。

## 构造函数

### `BondingAccessor`

```csharp
BondingAccessor(ClrGetterDelegate getter, ClrSetterDelegate setter)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `getter` | `ClrGetterDelegate` | 否 | 属性读取回调；`null` 表示不可读。 |
| `setter` | `ClrSetterDelegate` | 否 | 属性写入回调；`null` 表示不可写。 |

## 属性

- `ClrGetterDelegate Getter` — getter，或 `null`。
- `ClrSetterDelegate Setter` — setter，或 `null`。

## 参见

- [BondingGetter](API-Host-BondingGetter)
- [ClrGetterDelegate](API-Host-ClrGetterDelegate)
- [ClrSetterDelegate](API-Host-ClrSetterDelegate)
- [ScriptDatum.FromBondingAccessor](API-Host-ScriptDatum#frombondingaccessor)
