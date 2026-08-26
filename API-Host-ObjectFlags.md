# ObjectFlags

控制 `ScriptObject` 可变性的标志。

命名空间：`AuroraScript.Runtime.Types`。种类：enum。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

控制 `ScriptObject` 可变性的标志。

## 值

### `ObjectFlags.None`

不设置任何标志。

```csharp
var value = ObjectFlags.None;
```

### `ObjectFlags.Frozen`

对象已冻结，不能再修改。

```csharp
var value = ObjectFlags.Frozen;
```

### `ObjectFlags.Immutable`

对象不可变，通常用于内置常量。

```csharp
var value = ObjectFlags.Immutable;
```
