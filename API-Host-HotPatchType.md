# HotPatchType

控制动态补丁行为的标志。

命名空间：`AuroraScript.Core`。类型：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`HotPatchType` 选择 `ScriptDomain.DynamicPatch` 和 `ScriptDomain.DynamicPatchAsync` 应用补丁的方式。这些值为标志，因此 `IgnoreDepends` 可与替换或增量补丁组合使用。

## 快速参考

```csharp
domain.DynamicPatch(
    Path.GetFullPath("scripts/main.as"),
    "@module(MAIN); export func run() { return 42; }",
    HotPatchType.Replace);
```

已解析的完整路径选择目标模块。`@module` 名称会检查一致性，但不是补丁标识符。

## 值

| 值 | 说明 |
|---|---|
| `Replace` | 用补丁内容替换目标模块的所有成员。 |
| `Incremental` | 添加新成员，并更新名称匹配的现有成员。 |
| `IgnoreDepends` | 当导入模块已加载时，忽略依赖项更新。 |

### `HotPatchType.Replace`

用补丁内容替换目标模块的所有成员。

```csharp
var value = HotPatchType.Replace;
```

### `HotPatchType.Incremental`

添加新成员，并更新名称匹配的现有成员。

```csharp
var value = HotPatchType.Incremental;
```

### `HotPatchType.IgnoreDepends`

当导入模块已加载时，忽略依赖项更新。

```csharp
var value = HotPatchType.IgnoreDepends;
```
