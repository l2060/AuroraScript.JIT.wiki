# ValueKind

`ScriptDatum` 使用的带标签值种类。

命名空间：`AuroraScript.Runtime`。种类：enum。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`ScriptDatum` 使用的带标签值种类。

## 值

### `ValueKind.Null`

Null 值。

```csharp
var value = ValueKind.Null;
```

### `ValueKind.Boolean`

布尔值。

```csharp
var value = ValueKind.Boolean;
```

### `ValueKind.Number`

双精度数字。

```csharp
var value = ValueKind.Number;
```

### `ValueKind.String`

字符串值。

```csharp
var value = ValueKind.String;
```

### `ValueKind.Object`

基础对象值。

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

脚本可见的 CLR 类型包装器。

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
