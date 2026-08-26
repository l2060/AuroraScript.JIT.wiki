# StringBuffer

host 可从脚本接收或直接创建的运行时字符串构建器对象。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

host 可从脚本接收或直接创建的运行时字符串构建器对象。

## 快速参考

`StringBuffer` 的最小用法。

```csharp
var buffer = new StringBuffer("Aurora");

Console.WriteLine(buffer.Length); // 6
buffer.Release();
```

## 构造函数

### `StringBuffer()`

创建 `StringBuffer` 实例。

```csharp
StringBuffer()
```

**参数**

无。

**返回值**

新的 `StringBuffer` 实例。

### `StringBuffer(string initialValue)`

创建 `StringBuffer` 实例。

```csharp
StringBuffer(string initialValue)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `initialValue` | `string` | 是 | 初始缓冲区内容。 |

**返回值**

新的 `StringBuffer` 实例。

## 属性

### `Length`

```csharp
int Length
```

**参数**

无。

**返回值**

返回 `int`。

## 方法

### `Release`

```csharp
void Release()
```

**参数**

无。

**返回值**

无。

### `ToString`

```csharp
string ToString()
```

**参数**

无。

**返回值**

返回 `string`。
