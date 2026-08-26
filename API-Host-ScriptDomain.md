# ScriptDomain

隔离的脚本执行环境

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`ScriptDomain` 绑定到已编译的 `AuroraEngine`，但拥有独立的 `Global`、模块注册表以及可选的 `UserState`。运行时模块按已解析源的 `FullPath` 注册；下方基于名称的公开方法仅暴露显式声明 `@module(NAME);` 的模块。它实现 `IDisposable`，不再使用时必须释放。

## 属性

### `Global`

```csharp
ScriptGlobal Global
```

**返回值**

当前域全局、所属引擎以及可选状态。

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
Console.WriteLine(ReferenceEquals(domain.Engine, engine));
domain.Global.Define("REQUEST_ID", "r-42");
```

### `Engine`

```csharp
AuroraEngine Engine
```

**参数**

无。

**返回值**

返回 `AuroraEngine`。

### `UserState`

```csharp
ScriptObject UserState
```

**参数**

无。

**返回值**

返回 `ScriptObject`。

## 方法

### `Execute`

执行带有显式 `@module` 名称的模块中的导出方法。

```csharp
ScriptDatum Execute(string moduleName, string methodName)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, params ScriptObject[] arguments)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, params ScriptDatum[] arguments)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, ScriptObject userState, params ScriptObject[] arguments)
```

```csharp
ScriptDatum Execute(string moduleName, string methodName, ScriptObject userState, params ScriptDatum[] arguments)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `moduleName` | `string` | 是 | 显式 `@module` 名称。不使用文件名或路径推导的回退。 |
| `methodName` | `string` | 是 | 导出函数名称。 |
| `arguments` | `ScriptObject[] / ScriptDatum[]` | 视情况而定 | 传递给导出方法的参数；接受的元素类型取决于所选重载。 |
| `userState` | `ScriptObject` | 视情况而定 | 显式接受它的重载使用的每次调用宿主状态；不含此参数的重载使用域上下文。 |

**返回值**

`ScriptDatum` 结果。

匿名模块无法通过此 API 执行。它们仍可通过基于路径的导入供其他脚本使用。

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
var executionResult = domain.Execute(
    "MAIN",
    "main",
    ScriptDatum.FromNumber(20));
```

### `GetMethod`

获取用于高级宿主侧调用的已编译闭包。

```csharp
ClosureFunction GetMethod(string moduleName, string methodName)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `moduleName` | `string` | 是 | 显式 `@module` 名称。不搜索匿名模块。 |
| `methodName` | `string` | 是 | 导出函数名称。 |

**返回值**

用于高级调用的 `ClosureFunction`，或当显式模块名称或方法未找到时为 `null`。

```csharp
// Given an initialized ScriptDomain named domain:
var method = domain.GetMethod("MAIN", "main");
var invocationResult = method.InvokeClrDetached(ScriptDatum.FromNumber(20));
```

通常优先使用 `Execute`；仅在需要控制 `ScriptContext` 或反复调用闭包时使用 `GetMethod`。

### `GetModule`

```csharp
ScriptObject GetModule(string moduleName)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `moduleName` | `string` | 是 | 显式 `@module` 名称。不搜索匿名模块。 |

**返回值**

模块对象，或当没有匹配的显式命名模块时为 `ScriptObject.Null`。

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
```

### `DynamicPatch`

向域应用热补丁。

```csharp
void DynamicPatch(ScriptSource source, HotPatchType patchType)
```

```csharp
void DynamicPatch(string modulePath, string script, HotPatchType patchType)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `source` | `ScriptSource` | 视情况而定 | `ScriptSource` 重载提供的补丁源。 |
| `patchType` | `HotPatchType` | 是 | `HotPatchType` 标志。 |
| `modulePath` | `string` | 视情况而定 | 字符串重载使用的精确绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 视情况而定 | 补丁源文本。 |

**返回值**

无。

```csharp
// Given an initialized ScriptDomain named domain:
domain.DynamicPatch(
    Path.GetFullPath("scripts/main.as"),
    "@module(MAIN); export func run() { return 42; }",
    HotPatchType.Replace);
```

#### 行为与异常

> [!NOTE]
> 字符串重载需要当前 SourceResolver 根下的绝对文件路径或虚拟完整路径。组合解析器选择最长匹配根。已解析的完整路径选择目标；`@module` 名称从不作为目标。显式补丁名称不能重命名已在该路径加载的模块，而省略 `@module` 则保留其现有显式名称。新路径创建新的命名或匿名模块，受显式名称冲突检查约束。

### `DynamicPatchAsync`

异步向域应用热补丁。

```csharp
Task DynamicPatchAsync(ScriptSource source, HotPatchType patchType, CancellationToken cancellationToken = default)
```

```csharp
Task DynamicPatchAsync(string modulePath, string script, HotPatchType patchType, CancellationToken cancellationToken = default)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `source` | `ScriptSource` | 视情况而定 | `ScriptSource` 重载提供的补丁源。 |
| `patchType` | `HotPatchType` | 是 | 补丁操作与依赖行为。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消异步补丁操作的令牌。 |
| `modulePath` | `string` | 视情况而定 | 字符串重载使用的精确绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 视情况而定 | 字符串重载使用的替换或增量脚本源。 |

**返回值**

补丁完成时的 `Task`。

```csharp
// Given an initialized ScriptDomain named domain:
await domain.DynamicPatchAsync(
    Path.GetFullPath("scripts/main.as"),
    "export func added() { return 1; }",
    HotPatchType.Incremental);
```

`ScriptSource` 重载同样通过 `source.FullPath` 选择目标，而非通过声明的名称。

### `ReplacePatch`

用内存补丁源替换目标模块。

```csharp
void ReplacePatch(string modulePath, string script, bool ignoreDepends = false)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 已加载目标的精确绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量源。 |
| `ignoreDepends` | `bool` | 否 | 是否跳过依赖项更新。 |

**返回值**

无。

```csharp
// Given an initialized ScriptDomain named domain:
var mainPath = Path.GetFullPath("scripts/main.as");
domain.ReplacePatch(mainPath, "@module(MAIN); export func run() { return 42; }");
domain.IncrementalPatch(mainPath, "export func added() { return 1; }");
```

#### 行为与异常

> [!NOTE]
> `modulePath` 必须是当前 SourceResolver 根下的绝对文件路径或虚拟完整路径。它独立于 `@module` 标识目标；显式补丁名称必须与已加载模块匹配，而匿名补丁保留已加载名称。

### `ReplacePatchAsync`

```csharp
Task ReplacePatchAsync(string modulePath, string script, bool ignoreDepends = false, CancellationToken cancellationToken = default)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标模块的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量脚本源。 |
| `ignoreDepends` | `bool` | 否 | `true` 跳过依赖模块更新；否则为 `false`。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消异步补丁操作的令牌。 |

**返回值**

`Task`。

```csharp
// Given an initialized ScriptDomain named domain:
var mainPath = Path.GetFullPath("scripts/main.as");
await domain.ReplacePatchAsync(mainPath, "@module(MAIN); export func run() { return 42; }");
await domain.IncrementalPatchAsync(mainPath, "export func added() { return 1; }");
```

两次调用均针对 `mainPath`。第二段源是匿名的，但由于源标识未变，仍保留已加载模块的 `MAIN` 名称。

### `Dispose`

```csharp
void Dispose()
```

**参数**

无。

**返回值**

无。

释放域关联资源；之后不要再使用该域。

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
var executionResult = domain.Execute("MAIN", "run");
```

### `IncrementalPatch`

在目标模块中添加或更新成员。

```csharp
void IncrementalPatch(string modulePath, string script, bool ignoreDepends = false)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标模块的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量脚本源。 |
| `ignoreDepends` | `bool` | 否 | `true` 跳过依赖模块更新；否则为 `false`。 |

**返回值**

无。

#### 行为与异常

> [!NOTE]
> `modulePath` 必须是当前 SourceResolver 根下的绝对文件路径或虚拟完整路径。它独立于 `@module` 标识目标；显式补丁名称必须与已加载模块匹配，而匿名补丁保留已加载名称。

### `IncrementalPatchAsync`

```csharp
Task IncrementalPatchAsync(string modulePath, string script, bool ignoreDepends = false, CancellationToken cancellationToken = default)
```

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标模块的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量脚本源。 |
| `ignoreDepends` | `bool` | 否 | `true` 跳过依赖模块更新；否则为 `false`。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消异步补丁操作的令牌。 |

**返回值**

返回 `Task`。

#### 行为与异常

> [!NOTE]
> `modulePath` 必须是当前 SourceResolver 根下的绝对文件路径或虚拟完整路径。它独立于 `@module` 标识目标；显式补丁名称必须与已加载模块匹配，而匿名补丁保留已加载名称。
