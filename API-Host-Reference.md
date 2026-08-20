# .NET Host API 参考

> .NET Host API Reference

适用版本：**4.0.0**。

> Applies to **4.0.0**.

[返回 API 参考](API-Reference)

> [Back to API Reference](API-Reference)

此目录列出当前 `host-api.json` 中记录的全部公开宿主类型。每个类型都有独立页面和简单使用样例；核心集成类型提供可直接使用的 C# 示例，底层运行时类型同时列出完整公开签名、参数、返回值和调用形状。

> This directory lists every public host type recorded in the current `host-api.json`. Each type has its own page and a simple usage sample; core integration types provide directly usable C# examples, while lower-level runtime types also list their complete public signatures, parameters, returns, and call shapes.

<details open>
<summary>引擎与配置 · Engine and Configuration</summary>

- [AuroraEngine](API-Host-AuroraEngine)
- [EngineOptions](API-Host-EngineOptions)
- [RuntimeOptions](API-Host-RuntimeOptions)
- [RuntimeOptionsBuilder](API-Host-RuntimeOptionsBuilder)
- [CompilerOptions](API-Host-CompilerOptions)
- [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder)
- [OptimizationOptions](API-Host-OptimizationOptions)
- [OptimizationOptionsBuilder](API-Host-OptimizationOptionsBuilder)
- [OutputOptions](API-Host-OutputOptions)
- [OutputOptionsBuilder](API-Host-OutputOptionsBuilder)
- [CompileBlockOptions](API-Host-CompileBlockOptions)
- [CompiledBlock](API-Host-CompiledBlock)
- [CompilationMode](API-Host-CompilationMode)
- [OptimizeOptions](API-Host-OptimizeOptions)
- [StringPoolingStrategy](API-Host-StringPoolingStrategy)

</details>

<details>
<summary>源码与解析 · Sources and Resolution</summary>

- [ScriptSources](API-Host-ScriptSources)
- [IScriptSourceResolver](API-Host-IScriptSourceResolver)
- [ScriptSource](API-Host-ScriptSource)
- [ScriptSourceReference](API-Host-ScriptSourceReference)
- [ScriptSourceQuery](API-Host-ScriptSourceQuery)
- [ScriptResolveContext](API-Host-ScriptResolveContext)
- [MemorySource](API-Host-MemorySource)
- [MemorySourceResolver](API-Host-MemorySourceResolver)
- [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver)
- [FileScriptSourceResolver](API-Host-FileScriptSourceResolver)
- [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver)

</details>

<details>
<summary>执行、模块与热更新 · Execution, Modules, and Hot Patching</summary>

- [ScriptDomain](API-Host-ScriptDomain)
- [ScriptContext](API-Host-ScriptContext)
- [ScriptGlobal](API-Host-ScriptGlobal)
- [ScriptModule](API-Host-ScriptModule)
- [ClosureFunction](API-Host-ClosureFunction)
- [HotPatchType](API-Host-HotPatchType)

</details>

<details>
<summary>脚本值与运行时对象 · Script Values and Runtime Objects</summary>

- [ScriptDatum](API-Host-ScriptDatum)
- [ValueKind](API-Host-ValueKind)
- [ScriptObject](API-Host-ScriptObject)
- [ObjectFlags](API-Host-ObjectFlags)
- [ScriptArray](API-Host-ScriptArray)
- [ScriptHashMap](API-Host-ScriptHashMap)
- [StringBuffer](API-Host-StringBuffer)
- [StringValue](API-Host-StringValue)
- [NumberValue](API-Host-NumberValue)
- [BooleanValue](API-Host-BooleanValue)
- [NullValue](API-Host-NullValue)
- [ScriptDate](API-Host-ScriptDate)
- [ScriptRegex](API-Host-ScriptRegex)
- [ScriptProxy](API-Host-ScriptProxy)
- [ScriptEnumerator](API-Host-ScriptEnumerator)
- [ScriptError](API-Host-ScriptError)
- [ScriptType](API-Host-ScriptType)

</details>

<details>
<summary>CLR 互操作与回调 · CLR Interop and Callbacks</summary>

- [ClrTypeRegistry](API-Host-ClrTypeRegistry)
- [ClrType](API-Host-ClrType)
- [ClrInstanceObject](API-Host-ClrInstanceObject)
- [ClrMarshaller](API-Host-ClrMarshaller)
- [TypeAccess](API-Host-TypeAccess)
- [BondingFunction](API-Host-BondingFunction)
- [BondingGetter](API-Host-BondingGetter)
- [ClrDatumDelegate](API-Host-ClrDatumDelegate)
- [ClrGetterDelegate](API-Host-ClrGetterDelegate)
- [ScriptFunctionDelegate](API-Host-ScriptFunctionDelegate)
- [ScriptMethodDelegate](API-Host-ScriptMethodDelegate)
- [Extended](API-Host-Extended)

</details>

<details>
<summary>序列化、诊断与异常 · Serialization, Diagnostics, and Exceptions</summary>

- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
- [TypedDocumentException](API-Host-TypedDocumentException)
- [ScriptJsonSerializer](API-Host-ScriptJsonSerializer)
- [StandardScriptJsonSerializer](API-Host-StandardScriptJsonSerializer)
- [DebuggerScriptSerializer](API-Host-DebuggerScriptSerializer)
- [AuroraException](API-Host-AuroraException)
- [AuroraCompilationException](API-Host-AuroraCompilationException)
- [AuroraRuntimeException](API-Host-AuroraRuntimeException)
- [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic)
- [AuroraStackTrace](API-Host-AuroraStackTrace)
- [SourceSpan](API-Host-SourceSpan)
- [异常总览](API-Host-Exceptions)
  > [Exceptions Overview](API-Host-Exceptions)

</details>

## 使用边界

> Usage Boundaries

从 `AuroraEngine`、`EngineOptions`、`ScriptDomain`、`ScriptSources`、`ScriptGlobal` 和 `ScriptDatum` 开始即可完成多数宿主集成。`Runtime.Types`、原始 delegate 和 Resolver 实现类型面向高级集成；它们需要由宿主自行管理线程安全、生命周期和兼容性验证。

> Most host integrations can begin with `AuroraEngine`, `EngineOptions`, `ScriptDomain`, `ScriptSources`, `ScriptGlobal`, and `ScriptDatum`. `Runtime.Types`, raw delegates, and Resolver implementation types are for advanced integration; the host must manage thread safety, lifetime, and compatibility validation.
