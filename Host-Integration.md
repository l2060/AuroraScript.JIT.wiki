# 宿主集成

配置引擎、解析脚本源、隔离执行 domain、注入全局变量，并安全注册 CLR 类型。

适用于 **4.0.0**。

[首页](Home) · [.NET 宿主 API 参考](API-Host-Reference)

## 配置引擎与 Source Resolver

从 `EngineOptions.Default` 派生配置。内置 `ScriptSources` 工厂覆盖文件系统、内存和复合源。

```csharp
var memory = ScriptSources.Memory("mem://app/")
    .Add("main.as", """
        @module(MAIN);
        export func run() { return 42; }
        """);

var options = EngineOptions.Default.WithCompiler(compiler =>
{
    compiler.SourceResolver = memory;
    compiler.Mode = CompilationMode.Dynamic;
});

var engine = new AuroraEngine(options);
await engine.BuildAsync("main.as");
```

`BuildAsync()` 编译 Resolver 可见的所有源；`BuildAsync("main.as")` 从入口点及其 `import` / `include` 依赖构建。自定义 resolver 必须保留导入方上下文，以便相对路径从导入文件解析。

## 模块标识与宿主查找

`@module(NAME);` 是可选的显式名称元数据。`ScriptDomain.Execute`、`GetMethod`、`GetModule` 以及脚本 `global.getModule` 只能寻址显式声明了所请求名称的模块。没有 `@module` 的源保持匿名；不会从文件名或路径推导默认名称。

`import` 和 `include` 不使用该显式名称。Source Resolver 相对于导入方解析路径，规范化后的绝对或虚拟 `ScriptSourceReference.FullPath` 成为编译和运行时注册使用的模块标识。仅显式名称参与冲突检查，因此路径导入的辅助文件通常可保持匿名，即使不同目录中存在同名文件。

运行时，`ScriptModule.Name` 为可选显式名称，`ScriptModule.Source` 包含 resolver 引用。使用 `Source.FullPath` 作为标识；`Source.ModulePath` 是 resolver 相对源信息，而非名称或注册表键。

脚本可见的 `global.modules` 注册表在 `Source.FullPath` 下各存储一次模块；它不会在显式名称或 resolver 相对路径下重复模块对象。宿主名称 API 和 `global.getModule(name)` 扫描显式名称，而不添加另一个注册表键。`global.getModule` 在显式命名模块未加载时返回 `null`，且不会导入源代码；静态依赖应继续使用 `import`。

## 启用扩展包

文件系统和 HTTP 支持是显式的宿主能力。`EngineOptions.Default.Packages` 为空，因此在构造引擎前仅添加应用程序打算授予的扩展包。

```csharp
using AuroraScript.Core;

var options = EngineOptions.Default
    .WithPackages(packages =>
    {
        packages.Add(NativePackages.FileSystem);
        packages.Add(NativePackages.HttpClient);
    })
    .WithCompiler(compiler =>
        compiler.SourceResolver = ScriptSources.FileSystem("./scripts"));

var engine = new AuroraEngine(options);
```

脚本导入已启用的裸路径：

```aurorascript
import fs from "fs";
import http from "http";
```

已启用的裸路径在项目 resolver 之前解析。`./fs` 和 `../http` 仍是普通项目导入。扩展包按引擎和 domain 隔离，项目模块名不能与已启用的扩展包名冲突。

完整 API 见 [fs 扩展包](API-fs)、[http 扩展包](API-http) 和 [NativePackages 宿主 API](API-Host-NativePackages)。两种能力均以宿主进程的文件系统或网络权限运行；它们不是沙箱。

## 创建 Domain、State 与 Globals

每个 `ScriptDomain` 隔离其全局对象和模块实例。将用户状态定义为 `ScriptObject`（需要原生字段时用 `[NativeType]` 并 `AddNativeType` / `WithNativeTypes`）；脚本通过模块级 `context` 读取。

```csharp
using AuroraScript.Hosting;
using AuroraScript.Runtime;
using AuroraScript.Runtime.Types;

[NativeType("UserState")]
public sealed partial class UserState : ScriptObject
{
    [Export("name")] public string Name = "Aurora";
}

using var domain = engine.CreateDomain(userState: new UserState());
```

```aurorascript
@module(MAIN);
context user as UserState;

export native func player() UserState {
    return user;
}
```

`$native` 返回 `UserState`。语言不再提供 `$state`。

使用 `CreateDomain` 的配置回调注入宿主函数和值。若需要编辑器诊断，在单独的 `@global();` 文件中声明名称；声明不会生成运行时代码。

```csharp
using var domain = engine.CreateDomain(global =>
{
    global.Define("HOST_ADD", (Func<int, int, int>)((left, right) => left + right));
    global.Define("HOST_NAME", "Aurora");
});
```

```aurorascript
@global();

declare func HOST_ADD(left, right);
declare const HOST_NAME;
```

## CLR 互操作

仅注册明确打算供脚本使用的 CLR 类型，并使用别名保持脚本契约窄化。不要向不可信脚本暴露具备文件、网络或进程能力的类型。

```csharp
var options = EngineOptions.Default.WithRuntime(runtime =>
{
    runtime.RegisterCLRType<HostCalculator>("Calculator", TypeAccess.All);
});
var engine = new AuroraEngine(options);
```

```aurorascript
@module(MAIN);

export func add() {
    var calculator = new Calculator(5);
    return calculator.Add(37);
}
```

## 检查脚本值

`ScriptDatum.Kind` 是存储标签。Packed array、`StringBuffer`、`Path` 和 `HashMap` 保持 `ValueKind.Object`。调用 `ScriptDatum.TypeOf` 或 `GetTypeName` 获取脚本 `typeof` 字符串（`"Int8Array"`、`"StringBuffer"` 等）。见 [ValueKind](API-Host-ValueKind) 和 [ScriptDatum](API-Host-ScriptDatum)。

## 脚本原生类型

用 `[NativeType]` / `[Export]` 实现静态或可实例化的脚本 Type，而不是 `BondingFunction`。通过 `EngineOptions.WithCompiler(c => c.WithNativeTypes(...))` 选出应用 Type；引擎注册到共享全局。源生成器发出 Datum 适配器；未遮蔽且类型已证明的调用可直调 Core。普通实例方法动态调用时来自每个 NativeType 独享的生成原型；原生字段和 getter/setter 由生成的属性访问重写处理。引擎自有的 String / Number / Int64 / UInt64 也走同一目录：`NativeType.NativeReceiverType` 声明原始存储，[`ReceiverExportAttribute`](API-Host-ReceiverExportAttribute) 标记实例 Core，`NativeConstructor` 统一 `String(...)` 与 `new String(...)`。只有不存在可写导出槽时，生成的原型或 Type 才会冻结。完整规则、构造函数的 `base(NativePrototype)` 条件、签名、`declare type` 与诊断见 [脚本原生类型](Script-Native-Types)。

要实现脚本 `tdoc Type { ... }` / `tdoc Type [ ... ]` / `tdoc Type false` 以及宿主 TDoc 序列化，在 NativeType 上实现 [`INativeTypedDocument`](API-Host-INativeTypedDocument)，并把类型列入 `CompilerOptionsBuilder.WithNativeTypes`。

引擎始终提供 `Math`、`JSON`、`TDoc`、`console`、`Conv8` 和 `HotPatch`。`typeof` 为 `"type"`。`Conv8` 只在 [`UInt8Array`](API-UInt8Array) 上做二进制读写，见 [Conv8](API-Conv8)。

## 轻量代码块与已有模块

`CompileBlock` 接受直接执行的函数体。设置 `CompileBlockOptions.Domain` 后，可在块开头 import 该域已加载的用户模块或已启用扩展包；它不会创建运行时模块、加载依赖源码或重复初始化。native/const 成员可静态绑定，可变成员沿用动态访问。

带 import 的块固定绑定编译时的域；依赖被替换或已绑定的静态成员发生变化时应重新编译。用法见 [CompileBlockOptions](API-Host-CompileBlockOptions)，调用和释放规则见 [CompiledBlock](API-Host-CompiledBlock)。

## 按源路径热补丁

热补丁通过确切的解析后完整路径定位已加载模块，从不通过 `@module` 名称。因此宿主字符串重载需要绝对文件路径或配置 Source Resolver 下的虚拟完整路径。脚本侧 `HotPatch.replace` 和 `HotPatch.incremental` 可省略路径以补丁当前模块，或从当前模块的 `Source.FullPath` 目录解析相对路径。

补丁源中的显式名称必须与该路径已加载的名称匹配。从不同路径复用已加载名称属于冲突，而非选择该模块的方式。同路径补丁可省略 `@module`；此时保留现有模块对象及其显式名称。

若解析路径没有已加载模块，补丁会创建一个。省略 `@module` 时保持匿名；仅当没有其他路径的模块已使用该显式名称时才接受显式名称。

```csharp
var mainPath = Path.GetFullPath(Path.Combine("./scripts", "main.as"));
await domain.ReplacePatchAsync(
    mainPath,
    "@module(MAIN); export func run() { return 43; }");
```

## 生命周期与并发

domain 不再需要时调用 `Dispose()`。长期运行的宿主不应将单个可变 domain 视为未同步的共享状态。热补丁、全局变量和宿主对象的线程安全是宿主契约的一部分。

```csharp
using (var domain = engine.CreateDomain())
{
    var result = domain.Execute("MAIN", "run");
    Console.WriteLine(result);
}
```

相关页面：[AuroraEngine](API-Host-AuroraEngine)、[ScriptDomain](API-Host-ScriptDomain)、[ScriptSources](API-Host-ScriptSources)、[CLR 互操作](API-Host-ClrTypeRegistry)、[脚本原生类型](Script-Native-Types) 和 [安全边界](Troubleshooting-and-Security)。`AuroraScript.JIT` 已包含宿主源生成器；声明 `[NativeType]` 时不必再引用独立分析器包。

## 后续步骤

- [.NET 宿主 API 参考](API-Host-Reference) — 完整宿主类型与成员。
- [故障排查与安全](Troubleshooting-and-Security) — 隔离与故障诊断。
