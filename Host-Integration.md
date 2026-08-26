# 宿主集成

配置引擎、解析源码、隔离域、暴露全局对象，并安全注册 CLR 类型。

适用于 **4.0.0**。

[首页](Home) · [.NET 宿主 API 参考](API-Host-Reference)

<details>
<summary>本页目录</summary>

- [配置引擎与 Source Resolver](#configuring-the-engine-and-source-resolver)
- [创建域、状态与全局对象](#creating-domains-state-and-globals)
- [CLR 互操作](#clr-interop)
- [生命周期与并发](#lifetime-and-concurrency)
- [后续步骤](#next-steps)

</details>

## 配置引擎与 Source Resolver

从 `EngineOptions.Default` 派生配置。内置 `ScriptSources` 工厂覆盖文件系统、内存与组合源。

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

`BuildAsync()` 编译 Resolver 可见的所有源码；`BuildAsync("main.as")` 从入口点及其 `import` / `include` 依赖开始构建。自定义 Resolver 必须保留导入上下文，以便相对路径从导入文件解析。

## 创建域、状态与全局对象

每个 `ScriptDomain` 隔离其全局对象与模块实例。将用户状态定义为 `ScriptObject`；脚本通过 `$state` 读取。

```csharp
using AuroraScript.Runtime;
using AuroraScript.Runtime.Types;

public sealed class UserState : ScriptObject
{
    public UserState()
    {
        Define("Name", StringValue.Of("Aurora"));
        Define("Count", NumberValue.Of(3));
    }
}

using var domain = engine.CreateDomain(userState: new UserState());
```

```aurorascript
@module(MAIN);

export func stateName() {
    return $state.Name;
}
```

使用 `CreateDomain` 的配置回调注入宿主函数与值。若需要编辑器诊断，在单独的 `@global();` 文件中声明名称；声明不会生成运行时代码。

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

仅注册明确供脚本使用的 CLR 类型，并使用别名保持脚本契约精简。不要向不可信脚本暴露具备文件、网络或进程访问能力的类型。

```csharp
engine.RegisterType<HostCalculator>("Calculator", TypeAccess.All);
```

```aurorascript
@module(MAIN);

export func add() {
    var calculator = new Calculator(5);
    return calculator.Add(37);
}
```

## 生命周期与并发

域不再需要时调用 `Dispose()`。长期运行的宿主不应将单个可变域当作未同步的共享状态。热更新、全局对象与宿主对象的线程安全属于宿主契约的一部分。

```csharp
using (var domain = engine.CreateDomain())
{
    var result = domain.Execute("MAIN", "run");
    Console.WriteLine(result);
}
```

相关页面：[AuroraEngine](API-Host-AuroraEngine)、[ScriptDomain](API-Host-ScriptDomain)、[ScriptSources](API-Host-ScriptSources)、[CLR 互操作](API-Host-ClrTypeRegistry) 与 [安全边界](Troubleshooting-and-Security)。

## 后续步骤

- [.NET 宿主 API 参考](API-Host-Reference) 了解完整宿主类型与成员。
- [故障排查与安全](Troubleshooting-and-Security) 了解隔离与故障诊断。
