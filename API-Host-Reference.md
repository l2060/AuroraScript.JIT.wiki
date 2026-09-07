# .NET 宿主 API 参考

适用于 **AuroraScript.JIT 4.0.0**。

[API 参考](API-Reference) · [宿主集成](Host-Integration)

本目录列出当前 `host-api.json` 中记录的所有公开宿主类型。每种类型都有独立页面，并附带简明用法示例：核心集成类型提供可直接使用的 C# 示例，而较低层的运行时类型还会列出完整的公开签名、参数、返回值及调用形式。

新的集成通常只需要 [AuroraEngine](API-Host-AuroraEngine)、[EngineOptions](API-Host-EngineOptions)、[ScriptSources](API-Host-ScriptSources)、[ScriptDomain](API-Host-ScriptDomain)、[ScriptGlobal](API-Host-ScriptGlobal) 和 [ScriptDatum](API-Host-ScriptDatum)。

## 本页目录

- [引擎与配置](#引擎与配置)
- [源与解析](#源与解析)
- [执行、模块与热补丁](#执行模块与热补丁)
- [脚本值与运行时对象](#脚本值与运行时对象)
- [CLR 互操作与回调](#clr-互操作与回调)
- [宿主原生导出](#宿主原生导出)
- [序列化、诊断与异常](#序列化诊断与异常)
- [使用边界](#使用边界)

## 引擎与配置

引擎入口点：

- [AuroraEngine](API-Host-AuroraEngine)
- [EngineOptions](API-Host-EngineOptions)

可选原生模块：

- [NativePackages](API-Host-NativePackages)
- [NativePackageDefinition](API-Host-NativePackageDefinition)
- [NativePackagesBuilder](API-Host-NativePackagesBuilder)

选项对象：

- [RuntimeOptions](API-Host-RuntimeOptions)
- [CompilerOptions](API-Host-CompilerOptions)
- [OptimizationOptions](API-Host-OptimizationOptions)
- [OutputOptions](API-Host-OutputOptions)
- [CompileBlockOptions](API-Host-CompileBlockOptions)

选项构建器：

- [RuntimeOptionsBuilder](API-Host-RuntimeOptionsBuilder)
- [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder)
- [OptimizationOptionsBuilder](API-Host-OptimizationOptionsBuilder)
- [OutputOptionsBuilder](API-Host-OutputOptionsBuilder)

编译结果与枚举：

- [CompiledBlock](API-Host-CompiledBlock)
- [CompilationMode](API-Host-CompilationMode)
- [OptimizeOptions](API-Host-OptimizeOptions)

## 源与解析

入口点与契约：

- [ScriptSources](API-Host-ScriptSources)
- [IScriptSourceResolver](API-Host-IScriptSourceResolver)

源描述符与查找：

- [ScriptSource](API-Host-ScriptSource)
- [ScriptSourceReference](API-Host-ScriptSourceReference)
- [ScriptSourceQuery](API-Host-ScriptSourceQuery)
- [ScriptResolveContext](API-Host-ScriptResolveContext)
- [MemorySource](API-Host-MemorySource)

内置解析器：

- [MemorySourceResolver](API-Host-MemorySourceResolver)
- [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver)
- [FileScriptSourceResolver](API-Host-FileScriptSourceResolver)
- [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver)

## 执行、模块与热补丁

- [ScriptDomain](API-Host-ScriptDomain)
- [ScriptContext](API-Host-ScriptContext)
- [ScriptGlobal](API-Host-ScriptGlobal)
- [ScriptModule](API-Host-ScriptModule)
- [ClosureFunction](API-Host-ClosureFunction)
- [HotPatchType](API-Host-HotPatchType)

面向脚本的原生模块单独记录在 [fs](API-fs) 和 [http](API-http) 中。

已解析的 `ScriptSourceReference.FullPath` 即模块标识。`@module(NAME);` 仅添加 `ScriptDomain.Execute`、`GetMethod`、`GetModule` 以及脚本 `global.getModule` 使用的显式标签；匿名模块仍可通过路径导入。

## 脚本值与运行时对象

值模型：

- [ScriptDatum](API-Host-ScriptDatum)
- [ValueKind](API-Host-ValueKind)
- [ScriptType](API-Host-ScriptType)

对象与集合：

- [ScriptObject](API-Host-ScriptObject)
- [ObjectFlags](API-Host-ObjectFlags)
- [ScriptArray](API-Host-ScriptArray)
- [ScriptHashMap](API-Host-ScriptHashMap)
- [ScriptEnumerator](API-Host-ScriptEnumerator)

基本类型与文本值：

- [StringValue](API-Host-StringValue)
- [NumberValue](API-Host-NumberValue)
- [Int64Value](API-Host-Int64Value)
- [UInt64Value](API-Host-UInt64Value)
- [BooleanValue](API-Host-BooleanValue)
- [NullValue](API-Host-NullValue)
- [StringBuffer](API-Host-StringBuffer)

专用值：

- [ScriptDate](API-Host-ScriptDate)
- [ScriptRegex](API-Host-ScriptRegex)
- [ScriptProxy](API-Host-ScriptProxy)
- [ScriptError](API-Host-ScriptError)

## CLR 互操作与回调

类型注册与封送：

- [ClrTypeRegistry](API-Host-ClrTypeRegistry)
- [ClrType](API-Host-ClrType)
- [ClrInstanceObject](API-Host-ClrInstanceObject)
- [ClrMarshaller](API-Host-ClrMarshaller)
- [TypeAccess](API-Host-TypeAccess)

绑定对象与委托：

- [BondingFunction](API-Host-BondingFunction)
- [BondingAccessor](API-Host-BondingAccessor)
- [BondingGetter](API-Host-BondingGetter)
- [ClrDatumDelegate](API-Host-ClrDatumDelegate)
- [ClrGetterDelegate](API-Host-ClrGetterDelegate)
- [ClrSetterDelegate](API-Host-ClrSetterDelegate)
- [ScriptFunctionDelegate](API-Host-ScriptFunctionDelegate)
- [ScriptMethodDelegate](API-Host-ScriptMethodDelegate)

扩展辅助方法：

- [Extended](API-Host-Extended)

## 宿主原生导出

指南：[宿主原生导出](Host-Native-Exports)。

特性与枚举：

- [NativeTypeAttribute](API-Host-NativeTypeAttribute)
- [NativePackageAttribute](API-Host-NativePackageAttribute)
- [IAuroraNativeInstance](API-Host-IAuroraNativeInstance)
- [ExportAttribute](API-Host-ExportAttribute)
- [ReceiverExportAttribute](API-Host-ReceiverExportAttribute)
- [AuroraParamAttribute](API-Host-AuroraParamAttribute)
- [MatchLevel](API-Host-MatchLevel)
- [MatchFailure](API-Host-MatchFailure)
- [AuroraExportValueKind](API-Host-AuroraExportValueKind)
- [AuroraGeneratedExportAttribute](API-Host-AuroraGeneratedExportAttribute)
- [AuroraGeneratedConstantAttribute](API-Host-AuroraGeneratedConstantAttribute)
- [INativeTypedDocument](API-Host-INativeTypedDocument)
- [TypedDocumentOutput](API-Host-TypedDocumentOutput)
- [TypedDocumentInput](API-Host-TypedDocumentInput)

通过 `WithNativeTypes`、`AddNativeType` 或 `AddNativeTypes` 选出应用 Type；引擎把它们注册到共享全局。`Math`、`JSON`、`TDoc`、`console`、`Conv8`、`HotPatch` 始终可用。

## 序列化、诊断与异常

类型化文档：

- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
- [INativeTypedDocument](API-Host-INativeTypedDocument)
- [TypedDocumentOutput](API-Host-TypedDocumentOutput)
- [TypedDocumentInput](API-Host-TypedDocumentInput)
- [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
- [TypedDocumentOptions](API-Host-TypedDocumentOptions)
- [TypedDocumentException](API-Host-TypedDocumentException)

JSON 与调试器序列化：

- [ScriptJsonSerializer](API-Host-ScriptJsonSerializer)
- [StandardScriptJsonSerializer](API-Host-StandardScriptJsonSerializer)
- [DebuggerScriptSerializer](API-Host-DebuggerScriptSerializer)

异常与诊断：

- [异常概述](API-Host-Exceptions)
- [AuroraException](API-Host-AuroraException)
- [AuroraCompilationException](API-Host-AuroraCompilationException)
- [AuroraRuntimeException](API-Host-AuroraRuntimeException)
- [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic)
- [AuroraStackTrace](API-Host-AuroraStackTrace)
- [SourceSpan](API-Host-SourceSpan)

## 使用边界

- 大多数宿主集成可以完全基于 `AuroraEngine`、`EngineOptions`、`ScriptDomain`、`ScriptSources`、`ScriptGlobal` 和 `ScriptDatum` 构建。
- `Runtime.Types`、原始委托以及解析器实现类型面向高级集成。使用它们时，宿主需自行负责线程安全、对象生命周期以及兼容性验证。
- 关于如何将这些类型串联成完整流程的示例，请参阅[宿主集成](Host-Integration)和[宿主原生导出](Host-Native-Exports)；关于编译模式权衡，请参阅[性能与基准测试](Performance-and-Benchmarks)。
