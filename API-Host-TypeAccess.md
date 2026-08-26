# TypeAccess

控制已注册 CLR 类型的构造函数和静态成员访问。

命名空间：`AuroraScript.Runtime.Interop`。种类：enum。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

控制已注册 CLR 类型的构造函数和静态成员访问。

## 值

### `TypeAccess.Constructor`

允许公共实例构造函数。

```csharp
var value = TypeAccess.Constructor;
```

### `TypeAccess.Static`

允许公共静态属性、字段和方法。

```csharp
var value = TypeAccess.Static;
```

### `TypeAccess.All`

同时允许构造函数和静态成员。

```csharp
var value = TypeAccess.All;
```
