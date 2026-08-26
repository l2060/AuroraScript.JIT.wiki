# ScriptModule

已编译模块的运行时元数据

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`ScriptModule` 是模块对象，通常从 `ScriptDomain.GetModule` 或函数元数据获取。主要用于诊断、路径处理和高级 host 集成。

## 属性

### `Name`

```csharp
string Name
```

**返回值**

由 `@module` 声明的模块名称。

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
Console.WriteLine(module.Name); // MAIN
```

### `ModulePath`

相对于解析器的模块路径。

```csharp
string ModulePath
```

**返回值**

相对于解析器的模块路径。

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
Console.WriteLine(module.ModulePath);
```

### `FullPath`

模块源的标准化绝对文件路径或虚拟完整路径。

```csharp
string FullPath
```

**返回值**

源的绝对或虚拟完整路径。

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
Console.WriteLine(module.FullPath);
```
