# AuroraEngine

用于编译脚本、创建域、注册 CLR 类型以及编译轻量级代码块的主要宿主入口点。

命名空间：`AuroraScript`。类型：class。

[返回 .NET 宿主 API 参考](API-Host-Reference)

## 概述

`AuroraEngine` 是一套编译配置的核心。构造后，注册脚本所需的 CLR 类型和宿主全局原型，然后调用 `BuildAsync`；同一引擎随后可创建多个相互隔离的域。

引擎拥有已编译代码和配置；[ScriptDomain](API-Host-ScriptDomain) 拥有执行状态。构建一次，然后为每次隔离执行创建一个域。

## 快速参考

最小端到端宿主流程。

```csharp
var engine = new AuroraEngine(EngineOptions.Default);

await engine.BuildAsync("main.as");

using var domain = engine.CreateDomain();
var result = domain.Execute("MAIN", "main");
```

## 构造函数

### `AuroraEngine`

```csharp
AuroraEngine(EngineOptions options)
```

使用不可变的编译器、运行时、优化、输出及扩展包选项创建引擎。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `options` | `EngineOptions` | 是 | 引擎配置。不能为 `null`。 |

**返回值**

新的 `AuroraEngine` 实例。

**异常**

配置为 `null` 时抛出 [AuroraException](API-Host-AuroraException)。

已启用的 [NativePackages](API-Host-NativePackages) 在构造期间建立索引。引擎将其裸导入命名空间与 `Compiler.SourceResolver` 组合，并在其全局环境中注册新的模块实例；请在构造引擎之前修改选项，而非之后。

```csharp
var engine = new AuroraEngine(EngineOptions.Default);
```

## 字段

### `Global`

```csharp
ScriptGlobal Global
```

引擎级全局原型，供新域使用。

**参数**

无。

**返回值**

返回 `ScriptGlobal`。

**行为**

在创建域之前定义共享值；每个域仍会获得自己的全局对象。

```csharp
engine.Global.Define("APP_NAME", "Aurora");
```

### `ClrRegistry`

```csharp
ClrTypeRegistry ClrRegistry
```

面向脚本的 CLR 类型宿主侧注册表。

**参数**

无。

**返回值**

返回 `ClrTypeRegistry`。

```csharp
engine.ClrRegistry.RegisterType(typeof(DateTime), "HostDate", TypeAccess.Constructor);
```

## 方法

### `RegisterType`

```csharp
void RegisterType<T>(string alias = null, TypeAccess access = TypeAccess.All)
void RegisterType(Type type, string alias = null, TypeAccess access = TypeAccess.All)
```

在脚本可见别名下注册 CLR 类型。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `T` | type parameter | 是 | 要暴露的 CLR 类型。泛型重载使用。 |
| `type` | `Type` | 是 | 要暴露的 CLR 类型。非泛型重载使用。 |
| `alias` | `string` | 否 | 类型的脚本可见名称。 |
| `access` | `TypeAccess` | 否 | 允许的构造函数与静态成员访问。默认为 `TypeAccess.All`。 |

**返回值**

无。

**行为**

注册即向脚本授予能力，因此仅注册经过审查的类型，并暴露最小合适的 [TypeAccess](API-Host-TypeAccess)。

```csharp
engine.RegisterType<HostCalculator>("Calculator", TypeAccess.All);
```

### `BuildAsync`

```csharp
Task BuildAsync(params ScriptSource[] sources)
Task BuildAsync(CancellationToken cancellationToken = default)
Task BuildAsync(string entryPath, CancellationToken cancellationToken = default)
Task BuildAsync(IEnumerable<string> entryPaths, CancellationToken cancellationToken = default)
Task BuildAsync(CancellationToken cancellationToken, params ScriptSource[] sources)
```

编译模块及其 import/include 依赖图。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `sources` | `ScriptSource[]` | 否 | 显式指定要编译的源，而非通过解析器查找。 |
| `entryPath` | `string` | 是 | 通过 `Compiler.SourceResolver` 解析的单个入口路径。 |
| `entryPaths` | `IEnumerable<string>` | 是 | 通过 `Compiler.SourceResolver` 解析的多个入口路径。 |
| `cancellationToken` | `CancellationToken` | 否 | 用于取消编译的令牌。 |

**返回值**

编译完成时结束的 `Task`。

**行为**

- `BuildAsync(string)` 通过 `Compiler.SourceResolver` 解析入口路径并构建其依赖图。
- `BuildAsync()` 枚举 `Compiler.SourceResolver.GetAllSourcesAsync` 返回的所有源。
- 在模块分析之前，编译器扫描解析器可见的项目 `.as` 文件，并在存在时加载独立的 `@global()` 声明文件。
- `@global()` 声明是宿主全局的可选编译期契约，不依赖 `import` 或 `include`。
- 已启用的扩展包裸路径在项目源之前解析，而 `./name` 和 `../name` 仍为项目相对导入。
- 扩展包源是依赖项，不会加入无参源枚举。
- 已解析源的规范化 `ScriptSourceReference.FullPath` 即其图与运行时标识。
- 省略 `@module` 时源保持匿名；不会根据文件名或路径创建默认名称。
- 仅显式 `@module` 名称参与名称冲突检查。

**异常**

编译失败时抛出 [AuroraCompilationException](API-Host-AuroraCompilationException)，每个问题对应一条诊断。重复的项目显式名称，或与已启用扩展包冲突的显式项目名称，在链接阶段失败。匿名模块不会因文件名冲突。

```csharp
await engine.BuildAsync("main.as");
```

### `CompileBlock`

```csharp
CompiledBlock CompileBlock(string source, string[] parameters)
CompiledBlock CompileBlock(string source, CompileBlockOptions options = null)
```

编译可直接调用的函数体。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `source` | `string` | 是 | 语句体，而非模块源。 |
| `parameters` | `string[]` | 是 | 作为局部变量暴露的位置参数名。第一个重载使用。 |
| `options` | `CompileBlockOptions` | 否 | 参数名、源位置，以及导入已有依赖所绑定的域。 |

**返回值**

可调用、可释放的 [CompiledBlock](API-Host-CompiledBlock)。

**行为**

- `CompileBlock` 接受轻量函数体，可在开头 import 指定域中已经加载的用户模块或已启用扩展包，不创建运行时模块或重复初始化依赖。
- import 需要同一引擎创建的 `CompileBlockOptions.Domain`；相对路径按 `BaseDirectory` 和 `SourceName` 解析，依赖缺失时编译报错。
- `CompileBlock` 不支持 `@module`、`@global()`、`include`、`export` 或 `declare`。调用与生命周期规则见 [CompiledBlock](API-Host-CompiledBlock)。

```csharp
using var block = engine.CompileBlock("return left + right;", ["left", "right"]);
var result = block.Invoke(ScriptDatum.FromNumber(20), ScriptDatum.FromNumber(22));
```

### `CreateDomain`

```csharp
ScriptDomain CreateDomain(Action<ScriptGlobal> globalConfiguration, ScriptObject userState = null)
ScriptDomain CreateDomain(ScriptGlobal domainGlobal = null, ScriptObject userState = null)
```

创建用于已编译模块的已初始化执行域。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `globalConfiguration` | `Action<ScriptGlobal>` | 是 | 域全局配置回调。第一个重载使用。 |
| `domainGlobal` | `ScriptGlobal` | 否 | 自定义域环境，通常来自 `NewEnvironment()`。 |
| `userState` | `ScriptObject` | 否 | 附加到域的宿主状态。 |

**返回值**

已初始化的 [ScriptDomain](API-Host-ScriptDomain)。

**行为**

构建一次，然后为同一已编译代码上的隔离执行创建独立域。使用回调重载以暴露每域宿主服务或状态。

```csharp
using var domain = engine.CreateDomain(global => global.Define("HOST_VALUE", 42));
```

### `CreateEmptyDomain`

```csharp
ScriptDomain CreateEmptyDomain(Action<ScriptGlobal> globalConfiguration, ScriptObject userState = null)
```

创建不运行已编译模块初始化器的域。

**参数**

| 名称 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| `globalConfiguration` | `Action<ScriptGlobal>` | 是 | 域全局配置回调。 |
| `userState` | `ScriptObject` | 否 | 附加到域的宿主状态。 |

**返回值**

不运行已编译模块初始化器的 [ScriptDomain](API-Host-ScriptDomain)。

```csharp
using var domain = engine.CreateEmptyDomain(global => global.Define("MODE", "design"));
```

### `NewEnvironment`

```csharp
ScriptGlobal NewEnvironment()
```

创建继承自引擎全局的全局环境。

**参数**

无。

**返回值**

继承引擎 `Global` 的新 `ScriptGlobal`。

```csharp
var environment = engine.NewEnvironment();
environment.Define("TENANT", "north");
using var domain = engine.CreateDomain(environment);
```
