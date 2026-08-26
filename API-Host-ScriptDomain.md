# ScriptDomain

隔离的脚本执行环境

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

`ScriptDomain` 绑定到已编译的 `AuroraEngine`，但拥有独立的 `Global`、模块注册表和可选的 `UserState`。它实现 `IDisposable`，不再使用时必须释放。

## 属性

### `Global`

```csharp
ScriptGlobal Global
```

**返回值**

当前域的全局对象、所属引擎和可选状态。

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

执行导出的模块方法。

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

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `moduleName` | `string` | 是 | `@module` 名称。 |
| `methodName` | `string` | 是 | 导出函数名称。 |
| `arguments` | `ScriptObject[] / ScriptDatum[]` | 视情况而定 | 传递给导出方法的参数；接受的元素类型取决于所选重载。 |
| `userState` | `ScriptObject` | 视情况而定 | 显式接受此参数的重载使用的每次调用 host 状态；不含此参数的重载使用域上下文。 |

**返回值**

`ScriptDatum` 结果。

```csharp
// Given a configured AuroraEngine named engine:
using var domain = engine.CreateDomain();
var executionResult = domain.Execute(
    "MAIN",
    "main",
    ScriptDatum.FromNumber(20));
```

### `GetMethod`

获取用于高级 host 端调用的已编译闭包。

```csharp
ClosureFunction GetMethod(string moduleName, string methodName)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `moduleName` | `string` | 是 | 模块名称。 |
| `methodName` | `string` | 是 | 导出函数名称。 |

**返回值**

用于高级调用的 `ClosureFunction`。

```csharp
// Given an initialized ScriptDomain named domain:
var method = domain.GetMethod("MAIN", "main");
var invocationResult = method.InvokeClrDetached(ScriptDatum.FromNumber(20));
```

通常优先使用 `Execute`；仅在需要控制 `ScriptContext` 或重复调用闭包时使用 `GetMethod`。

### `GetModule`

```csharp
ScriptObject GetModule(string moduleName)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `moduleName` | `string` | 是 | 模块名称。 |

**返回值**

模块对象。

```csharp
// Given an initialized ScriptDomain named domain:
var module = domain.GetModule("MAIN");
```

### `DynamicPatch`

对域应用热补丁。

```csharp
void DynamicPatch(ScriptSource source, HotPatchType patchType)
```

```csharp
void DynamicPatch(string modulePath, string script, HotPatchType patchType)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `source` | `ScriptSource` | 视情况而定 | 提供给 `ScriptSource` 重载的补丁源。 |
| `patchType` | `HotPatchType` | 是 | `HotPatchType` 标志。 |
| `modulePath` | `string` | 视情况而定 | 字符串重载使用的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 视情况而定 | 补丁源文本。 |

**返回值**

无。

```csharp
// Given an initialized ScriptDomain named domain:
domain.DynamicPatch(
    "scripts/main.as",
    "@module(MAIN); export func run() { return 42; }",
    HotPatchType.Replace);
```

#### 行为与异常

> [!NOTE]
> 字符串重载需要绝对文件路径或当前 SourceResolver 根目录下的虚拟完整路径。复合解析器选择最长匹配的根目录。

### `DynamicPatchAsync`

异步对域应用热补丁。

```csharp
Task DynamicPatchAsync(ScriptSource source, HotPatchType patchType, CancellationToken cancellationToken = default)
```

```csharp
Task DynamicPatchAsync(string modulePath, string script, HotPatchType patchType, CancellationToken cancellationToken = default)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `source` | `ScriptSource` | 视情况而定 | 提供给 `ScriptSource` 重载的补丁源。 |
| `patchType` | `HotPatchType` | 是 | 补丁操作与依赖行为。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消异步补丁操作的令牌。 |
| `modulePath` | `string` | 视情况而定 | 字符串重载使用的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 视情况而定 | 字符串重载使用的替换或增量脚本源。 |

**返回值**

补丁完成时的 `Task`。

```csharp
// Given an initialized ScriptDomain named domain:
await domain.DynamicPatchAsync(
    "scripts/main.as",
    "export func added() { return 1; }",
    HotPatchType.Incremental);
```

### `ReplacePatch`

使用内存补丁源替换目标模块。

```csharp
void ReplacePatch(string modulePath, string script, bool ignoreDepends = false)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标路径。 |
| `script` | `string` | 是 | 替换或增量源。 |
| `ignoreDepends` | `bool` | 否 | 是否跳过依赖更新。 |

**返回值**

无。

```csharp
// Given an initialized ScriptDomain named domain:
domain.ReplacePatch("scripts/main.as", "@module(MAIN); export func run() { return 42; }");
domain.IncrementalPatch("scripts/main.as", "export func added() { return 1; }");
```

#### 行为与异常

> [!NOTE]
> modulePath 必须是当前 SourceResolver 根目录下的绝对文件路径或虚拟完整路径。

### `ReplacePatchAsync`

```csharp
Task ReplacePatchAsync(string modulePath, string script, bool ignoreDepends = false, CancellationToken cancellationToken = default)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标模块的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量脚本源。 |
| `ignoreDepends` | `bool` | 否 | `true` 跳过依赖模块更新；否则为 `false`。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消异步补丁操作的令牌。 |

**返回值**

`Task`。

```csharp
// Given an initialized ScriptDomain named domain:
await domain.ReplacePatchAsync("scripts/main.as", "@module(MAIN); export func run() { return 42; }");
await domain.IncrementalPatchAsync("scripts/main.as", "export func added() { return 1; }");
```

### `Dispose`

```csharp
void Dispose()
```

**参数**

无。

**返回值**

无。

释放与域关联的资源；之后不要再使用该域。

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

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标模块的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量脚本源。 |
| `ignoreDepends` | `bool` | 否 | `true` 跳过依赖模块更新；否则为 `false`。 |

**返回值**

无。

#### 行为与异常

> [!NOTE]
> modulePath 必须是当前 SourceResolver 根目录下的绝对文件路径或虚拟完整路径。

### `IncrementalPatchAsync`

```csharp
Task IncrementalPatchAsync(string modulePath, string script, bool ignoreDepends = false, CancellationToken cancellationToken = default)
```

**参数**

| 名称 | 类型 | 必填 | 描述 |
|---|---|---:|---|
| `modulePath` | `string` | 是 | 目标模块的绝对文件路径或虚拟完整路径。 |
| `script` | `string` | 是 | 替换或增量脚本源。 |
| `ignoreDepends` | `bool` | 否 | `true` 跳过依赖模块更新；否则为 `false`。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消异步补丁操作的令牌。 |

**返回值**

返回 `Task`。

#### 行为与异常

> [!NOTE]
> modulePath 必须是当前 SourceResolver 根目录下的绝对文件路径或虚拟完整路径。
