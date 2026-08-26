# OutputOptionsBuilder

`EngineOptions.WithOutput` 使用的可变构建器。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`EngineOptions.WithOutput` 使用的可变构建器。

## 快速参考

```csharp
var options = EngineOptions.Default.WithOutput(builder => builder.WithAssemblyFile("generated/AuroraScripts.dll").WithConfused(false));
```

## 构造函数

### `OutputOptionsBuilder(OutputOptions options)`

从现有不可变选项初始化构建器。

```csharp
OutputOptionsBuilder(OutputOptions options)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `options` | `OutputOptions` | 是 | 复制到可变构建器中的选项。 |

**返回值**

新的构建器实例。

## 属性

### `AssemblyFile`

获取或设置持久化程序集输出路径。

```csharp
string AssemblyFile
```

**参数**

无。

**返回值**

返回 `string`。

### `Confused`

获取或设置输出混淆。

```csharp
bool Confused
```

**参数**

无。

**返回值**

返回 `bool`。

## 方法

### `WithAssemblyFile`

设置 `AssemblyFile` 并返回此构建器以支持链式调用。

```csharp
OutputOptionsBuilder WithAssemblyFile(string value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `string` | 是 | 持久化程序集输出路径的新值。 |

**返回值**

返回 `OutputOptionsBuilder`。

### `WithConfused`

设置 `Confused` 并返回此构建器以支持链式调用。

```csharp
OutputOptionsBuilder WithConfused(bool value)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `value` | `bool` | 是 | 输出混淆的新值。 |

**返回值**

返回 `OutputOptionsBuilder`。
