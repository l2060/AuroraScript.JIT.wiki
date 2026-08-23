# Host Integration

Configure the engine, resolve script sources, isolate execution domains, inject globals, and register CLR types safely.

Applies to **4.0.0**.

[Home](Home) · [.NET Host API Reference](API-Host-Reference)

## Configuring the Engine and Source Resolver

Derive configuration from `EngineOptions.Default`. Built-in `ScriptSources` factories cover file-system, memory, and composite sources.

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

`BuildAsync()` compiles every resolver-visible source; `BuildAsync("main.as")` builds from the entry point and its `import` / `include` dependencies. A custom resolver must preserve importer context so relative paths resolve from the importing file.

## Enabling Native Modules

File-system and HTTP support are explicit host capabilities. `EngineOptions.Default.BuiltIns` is empty, so add only the modules the application intends to grant before constructing the engine.

```csharp
using AuroraScript.Runtime.Package;

var options = EngineOptions.Default
    .WithBuiltIns(builtIns =>
    {
        builtIns.Add(BuiltInModules.FileSystem);
        builtIns.Add(BuiltInModules.HttpClient);
    })
    .WithCompiler(compiler =>
        compiler.SourceResolver = ScriptSources.FileSystem("./scripts"));

var engine = new AuroraEngine(options);
```

Scripts import the enabled bare paths:

```aurorascript
import fs from "fs";
import http from "http";
```

Bare enabled paths resolve before the project resolver. `./fs` and `../http` remain normal project imports. Built-in module objects are isolated per engine and domain, and a project module name cannot collide with an enabled native module name.

See the complete [fs API](API-fs), [http API](API-http), and [BuiltInModules host API](API-Host-BuiltInModules). Both capabilities operate with the host process's file-system or network authority; they are not a sandbox.

## Creating Domains, State, and Globals

Each `ScriptDomain` isolates its global object and module instances. Define user state as a `ScriptObject`; scripts read it through `$state`.

```csharp
using AuroraScript.Runtime;
using AuroraScript.Runtime.Types;

public sealed class UserState : ScriptObject
{
    public Int64 Count = 3;
    public UserState()
    {
        Define("Name", StringValue.Of("Aurora"));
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

Use `CreateDomain`'s configuration callback to inject host functions and values. When editor diagnostics are desired, declare the names in a separate `@global();` file; declarations do not generate runtime code.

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

## CLR Interop

Register only CLR types explicitly intended for scripts, and use aliases to keep the script contract narrow. Do not expose file-, network-, or process-capable types to untrusted scripts.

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

## Lifetime and Concurrency

Call `Dispose()` when a domain is no longer needed. A long-running host should not treat one mutable domain as unsynchronized shared state. Thread safety of hot patching, globals, and host objects is part of the host contract.

```csharp
using (var domain = engine.CreateDomain())
{
    var result = domain.Execute("MAIN", "run");
    Console.WriteLine(result);
}
```

Related pages: [AuroraEngine](API-Host-AuroraEngine), [ScriptDomain](API-Host-ScriptDomain), [ScriptSources](API-Host-ScriptSources), [CLR interop](API-Host-ClrTypeRegistry), and [security boundaries](Troubleshooting-and-Security).

## Next steps

- [.NET Host API Reference](API-Host-Reference) for complete host types and members.
- [Troubleshooting and Security](Troubleshooting-and-Security) for isolation and failure diagnosis.
