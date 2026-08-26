# SourceSpan

诊断使用的源代码位置范围。

命名空间：`AuroraScript.Compiler`。种类：struct。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

诊断使用的源代码位置范围。

## 快速参考

`SourceSpan` 的最小用法。

```csharp
var span = new SourceSpan
{
    FileName = "main.as",
    StartLine = 1,
    StartColumn = 1,
    EndLine = 1,
    EndColumn = 10
};

Console.WriteLine(span);
```

## 属性

### `None`

```csharp
static readonly SourceSpan None
```

**参数**

无。

**返回值**

返回 `SourceSpan`。

```csharp
var noLocation = SourceSpan.None;
```

### `StartLine`

```csharp
int StartLine
```

**参数**

无。

**返回值**

返回 `int`。

### `StartColumn`

```csharp
int StartColumn
```

**参数**

无。

**返回值**

返回 `int`。

### `EndLine`

```csharp
int EndLine
```

**参数**

无。

**返回值**

返回 `int`。

### `EndColumn`

```csharp
int EndColumn
```

**参数**

无。

**返回值**

返回 `int`。

### `Offset`

```csharp
int Offset
```

**参数**

无。

**返回值**

返回 `int`。

### `Length`

```csharp
int Length
```

**参数**

无。

**返回值**

返回 `int`。

### `FileName`

```csharp
string FileName
```

**参数**

无。

**返回值**

返回 `string`。

## 方法

### `ToString`

```csharp
string ToString()
```

**参数**

无。

**返回值**

返回 `string`。
