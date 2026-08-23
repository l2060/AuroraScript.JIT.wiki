# .NET Host API Reference

Applies to **AuroraScript.JIT 4.0.0**.

[API Reference](API-Reference) · [Host Integration](Host-Integration)

This directory lists every public host type recorded in the current `host-api.json`. Each type has its own page with a simple usage sample: core integration types provide directly usable C# examples, while lower-level runtime types also list their complete public signatures, parameters, returns, and call shapes.

New integrations usually need only [AuroraEngine](API-Host-AuroraEngine), [EngineOptions](API-Host-EngineOptions), [ScriptSources](API-Host-ScriptSources), [ScriptDomain](API-Host-ScriptDomain), [ScriptGlobal](API-Host-ScriptGlobal), and [ScriptDatum](API-Host-ScriptDatum).

## On This Page

- [Engine and Configuration](#engine-and-configuration)
- [Sources and Resolution](#sources-and-resolution)
- [Execution, Modules, and Hot Patching](#execution-modules-and-hot-patching)
- [Script Values and Runtime Objects](#script-values-and-runtime-objects)
- [CLR Interop and Callbacks](#clr-interop-and-callbacks)
- [Serialization, Diagnostics, and Exceptions](#serialization-diagnostics-and-exceptions)
- [Usage Boundaries](#usage-boundaries)

## Engine and Configuration

Engine entry points:

- [AuroraEngine](API-Host-AuroraEngine)
- [EngineOptions](API-Host-EngineOptions)

Opt-in native modules:

- [BuiltInModules](API-Host-BuiltInModules)
- [BuiltInModuleDefinition](API-Host-BuiltInModuleDefinition)
- [BuiltInModulesBuilder](API-Host-BuiltInModulesBuilder)

Option objects:

- [RuntimeOptions](API-Host-RuntimeOptions)
- [CompilerOptions](API-Host-CompilerOptions)
- [OptimizationOptions](API-Host-OptimizationOptions)
- [OutputOptions](API-Host-OutputOptions)
- [CompileBlockOptions](API-Host-CompileBlockOptions)

Option builders:

- [RuntimeOptionsBuilder](API-Host-RuntimeOptionsBuilder)
- [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder)
- [OptimizationOptionsBuilder](API-Host-OptimizationOptionsBuilder)
- [OutputOptionsBuilder](API-Host-OutputOptionsBuilder)

Compilation results and enumerations:

- [CompiledBlock](API-Host-CompiledBlock)
- [CompilationMode](API-Host-CompilationMode)
- [OptimizeOptions](API-Host-OptimizeOptions)
- [StringPoolingStrategy](API-Host-StringPoolingStrategy)

## Sources and Resolution

Entry points and contracts:

- [ScriptSources](API-Host-ScriptSources)
- [IScriptSourceResolver](API-Host-IScriptSourceResolver)

Source descriptors and lookup:

- [ScriptSource](API-Host-ScriptSource)
- [ScriptSourceReference](API-Host-ScriptSourceReference)
- [ScriptSourceQuery](API-Host-ScriptSourceQuery)
- [ScriptResolveContext](API-Host-ScriptResolveContext)
- [MemorySource](API-Host-MemorySource)

Built-in resolvers:

- [MemorySourceResolver](API-Host-MemorySourceResolver)
- [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver)
- [FileScriptSourceResolver](API-Host-FileScriptSourceResolver)
- [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver)

## Execution, Modules, and Hot Patching

- [ScriptDomain](API-Host-ScriptDomain)
- [ScriptContext](API-Host-ScriptContext)
- [ScriptGlobal](API-Host-ScriptGlobal)
- [ScriptModule](API-Host-ScriptModule)
- [ClosureFunction](API-Host-ClosureFunction)
- [HotPatchType](API-Host-HotPatchType)

Script-facing shipped modules are documented separately as [fs](API-fs) and [http](API-http).

Resolved `ScriptSourceReference.FullPath` is module identity. `@module(NAME);` adds only the explicit label used by `ScriptDomain.Execute`, `GetMethod`, `GetModule`, and script `global.getModule`; anonymous modules remain importable by path.

## Script Values and Runtime Objects

Value model:

- [ScriptDatum](API-Host-ScriptDatum)
- [ValueKind](API-Host-ValueKind)
- [ScriptType](API-Host-ScriptType)

Objects and collections:

- [ScriptObject](API-Host-ScriptObject)
- [ObjectFlags](API-Host-ObjectFlags)
- [ScriptArray](API-Host-ScriptArray)
- [ScriptHashMap](API-Host-ScriptHashMap)
- [ScriptEnumerator](API-Host-ScriptEnumerator)

Primitive and text values:

- [StringValue](API-Host-StringValue)
- [NumberValue](API-Host-NumberValue)
- [BooleanValue](API-Host-BooleanValue)
- [NullValue](API-Host-NullValue)
- [StringBuffer](API-Host-StringBuffer)

Specialized values:

- [ScriptDate](API-Host-ScriptDate)
- [ScriptRegex](API-Host-ScriptRegex)
- [ScriptProxy](API-Host-ScriptProxy)
- [ScriptError](API-Host-ScriptError)

## CLR Interop and Callbacks

Type registration and marshalling:

- [ClrTypeRegistry](API-Host-ClrTypeRegistry)
- [ClrType](API-Host-ClrType)
- [ClrInstanceObject](API-Host-ClrInstanceObject)
- [ClrMarshaller](API-Host-ClrMarshaller)
- [TypeAccess](API-Host-TypeAccess)

Bonding objects and delegates:

- [BondingFunction](API-Host-BondingFunction)
- [BondingGetter](API-Host-BondingGetter)
- [ClrDatumDelegate](API-Host-ClrDatumDelegate)
- [ClrGetterDelegate](API-Host-ClrGetterDelegate)
- [ScriptFunctionDelegate](API-Host-ScriptFunctionDelegate)
- [ScriptMethodDelegate](API-Host-ScriptMethodDelegate)

Extension helpers:

- [Extended](API-Host-Extended)

## Serialization, Diagnostics, and Exceptions

Typed documents:

- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
- [TypedDocumentException](API-Host-TypedDocumentException)

JSON and debugger serialization:

- [ScriptJsonSerializer](API-Host-ScriptJsonSerializer)
- [StandardScriptJsonSerializer](API-Host-StandardScriptJsonSerializer)
- [DebuggerScriptSerializer](API-Host-DebuggerScriptSerializer)

Exceptions and diagnostics:

- [Exceptions Overview](API-Host-Exceptions)
- [AuroraException](API-Host-AuroraException)
- [AuroraCompilationException](API-Host-AuroraCompilationException)
- [AuroraRuntimeException](API-Host-AuroraRuntimeException)
- [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic)
- [AuroraStackTrace](API-Host-AuroraStackTrace)
- [SourceSpan](API-Host-SourceSpan)

## Usage Boundaries

- Most host integrations can be built entirely from `AuroraEngine`, `EngineOptions`, `ScriptDomain`, `ScriptSources`, `ScriptGlobal`, and `ScriptDatum`.
- `Runtime.Types`, raw delegates, and resolver implementation types target advanced integrations. When using them, the host is responsible for thread safety, object lifetime, and compatibility validation.
- For end-to-end examples of wiring these types together, see [Host Integration](Host-Integration); for compilation-mode trade-offs, see [Performance and Benchmarks](Performance-and-Benchmarks).
