# ValueKind

`ScriptDatum` 的存储与热路径分派标签。

命名空间：`AuroraScript.Runtime`。类型：enum。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ValueKind` 标识 [ScriptDatum](API-Host-ScriptDatum) 的存储方式。它**不是**脚本类型名称注册表。

打包数组（`Int8Array`、`UInt8Array`、…）、`StringBuffer`、`Path` 和 `HashMap` 仍为 `ValueKind.Object`。`Int64` / `UInt64` 是特权精确整数存储标签。使用 `ScriptDatum.TypeOf` 或 `GetTypeName`（与脚本 `typeof` 运算符同名）获取类型标识。不要为新原生对象类型添加枚举成员；剩余标志位保留给特权存储形态。

## 值

### `ValueKind.Null`

空值。

```csharp
var value = ValueKind.Null;
```

### `ValueKind.Boolean`

布尔值。

```csharp
var value = ValueKind.Boolean;
```

### `ValueKind.Number`

双精度数。

```csharp
var value = ValueKind.Number;
```

### `ValueKind.Int64`

精确有符号 64 位整数。脚本 `typeof` 为 `"int64"`。

```csharp
var value = ValueKind.Int64;
```

### `ValueKind.UInt64`

精确无符号 64 位整数。脚本 `typeof` 为 `"uint64"`。

```csharp
var value = ValueKind.UInt64;
```

### `ValueKind.String`

字符串值。

```csharp
var value = ValueKind.String;
```

### `ValueKind.Object`

基于对象的基础值，包括打包数组、`StringBuffer`、`Path`、`HashMap` 以及普通对象。

```csharp
var value = ValueKind.Object;
```

### `ValueKind.Array`

脚本数组对象。

```csharp
var value = ValueKind.Array;
```

### `ValueKind.Date`

日期对象。

```csharp
var value = ValueKind.Date;
```

### `ValueKind.Regex`

正则表达式对象。

```csharp
var value = ValueKind.Regex;
```

### `ValueKind.Function`

脚本闭包函数。

```csharp
var value = ValueKind.Function;
```

### `ValueKind.Type`

面向脚本的 CLR 类型包装器。

```csharp
var value = ValueKind.Type;
```

### `ValueKind.ClrFunction`

CLR 方法包装函数。

```csharp
var value = ValueKind.ClrFunction;
```

### `ValueKind.ClrBonding`

CLR 绑定函数。

```csharp
var value = ValueKind.ClrBonding;
```

### `ValueKind.Error`

脚本错误对象。

```csharp
var value = ValueKind.Error;
```
