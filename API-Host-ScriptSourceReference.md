# ScriptSourceReference

解析 import/include 路径后解析器返回的稳定标识。

命名空间：`AuroraScript.Core`。种类：struct。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

解析 import/include 路径后解析器返回的稳定标识。

## 快速参考

`ScriptSourceReference` 的最小用法。

```csharp
var reference = new ScriptSourceReference(
    "mem://app/",
    "main.as");

Console.WriteLine(reference.FullPath); // mem://app/main.as
```

## 构造函数

### `ScriptSourceReference(string baseDirectory, string fullPath)`

创建 `ScriptSourceReference` 实例。

```csharp
ScriptSourceReference(string baseDirectory, string fullPath)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `baseDirectory` | `string` | 是 | 与源引用关联的解析器根目录。 |
| `fullPath` | `string` | 是 | 标准化的绝对路径或虚拟源标识符。 |

**返回值**

新的 `ScriptSourceReference` 实例。

### `ScriptSourceReference(string baseDirectory, string fullPath, string modulePath)`

创建 `ScriptSourceReference` 实例。

```csharp
ScriptSourceReference(string baseDirectory, string fullPath, string modulePath)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `baseDirectory` | `string` | 是 | 与源引用关联的解析器根目录。 |
| `fullPath` | `string` | 是 | 标准化的绝对路径或虚拟源标识符。 |
| `modulePath` | `string` | 是 | 编译器和运行时名称使用的模块相对路径。 |

**返回值**

新的 `ScriptSourceReference` 实例。

## 属性

### `BaseDirectory`

应读取此引用的解析器根目录。

```csharp
string BaseDirectory
```

**参数**

无。

**返回值**

返回 `string`。

### `FullPath`

标准化的绝对文件路径或虚拟源标识符。

```csharp
string FullPath
```

**参数**

无。

**返回值**

返回 `string`。

### `ModulePath`

编译器/运行时名称使用的模块相对路径。

```csharp
string ModulePath
```

**参数**

无。

**返回值**

返回 `string`。
