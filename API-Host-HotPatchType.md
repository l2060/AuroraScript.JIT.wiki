# HotPatchType

控制动态补丁行为的标志。

命名空间：`AuroraScript.Core`。类型：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`HotPatchType` 选择 `ScriptDomain.DynamicPatch` 和 `ScriptDomain.DynamicPatchAsync` 如何应用补丁。这些值是标志，因此 `IgnoreDepends` 可以与替换或增量补丁组合。

## 快速参考

```csharp
domain.DynamicPatch(
    "scripts/main.as",
    "@module(MAIN); export func run() { return 42; }",
    HotPatchType.Replace);
```

## 值

| 值 | 说明 |
|---|---|
| `Replace` | 用补丁内容替换目标模块的所有成员。 |
| `Incremental` | 添加新成员并更新名称匹配的现有成员。 |
| `IgnoreDepends` | 当导入的模块已加载时忽略依赖更新。 |

### `HotPatchType.Replace`

用补丁内容替换目标模块的所有成员。

```csharp
var value = HotPatchType.Replace;
```

### `HotPatchType.Incremental`

添加新成员并更新名称匹配的现有成员。

```csharp
var value = HotPatchType.Incremental;
```

### `HotPatchType.IgnoreDepends`

当导入的模块已加载时忽略依赖更新。

```csharp
var value = HotPatchType.IgnoreDepends;
```
