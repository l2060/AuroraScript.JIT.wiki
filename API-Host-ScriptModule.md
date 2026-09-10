# ScriptModule

已编译模块的运行时元数据

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ScriptModule` 是单个已解析脚本源的运行时对象。命名模块可通过 `ScriptDomain.GetModule` 获取；匿名模块通过脚本导入或函数元数据访问，而非宿主名称查找。

运行时标识为 `Source.FullPath`。`Name` 仅是宿主 API 和脚本 `global.getModule` 使用的可选显式查找标签。

外部只能访问导出成员。读取或成员调用未导出的成员返回脚本 `null`；调用实参仍求值，隐藏函数体不执行。模块内部仍可访问自己的私有成员。

## 属性

### `Name`

```csharp
string Name
```

**返回值**

由 `@module` 声明的模块名称，匿名模块为 `null`。运行时绝不会从文件名或路径推导此值。

```csharp
// Given an initialized ScriptDomain named domain:
var module = (ScriptModule)domain.GetModule("MAIN");
Console.WriteLine(module.Name); // MAIN
```

### `Source`

已解析的源引用，用于标识模块。

```csharp
ScriptSourceReference Source
```

**返回值**

解析器根、解析器相对路径以及规范化的绝对或虚拟路径。`Source.FullPath` 标识模块；`Source.ModulePath` 是解析器相对源信息，不是模块名称或注册表键。

```csharp
// Given an initialized ScriptDomain named domain:
var module = (ScriptModule)domain.GetModule("MAIN");
Console.WriteLine(module.Source.ModulePath);
Console.WriteLine(module.Source.FullPath);
```
