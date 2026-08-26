# .NET 宿主 API 参考

适用于 **AuroraScript.JIT 4.0.0**。

[API 参考](API-Reference) · [宿主集成](Host-Integration)

本目录列出当前 `host-api.json` 中记录的每个公共宿主类型。每种类型都有独立页面，包含简单用法示例：核心集成类型提供可直接使用的 C# 示例，而较低级别的运行时类型还列出其完整的公共签名、参数、返回值和调用形状。

新集成通常只需要 [AuroraEngine](API-Host-AuroraEngine)、[EngineOptions](API-Host-EngineOptions)、[ScriptSources](API-Host-ScriptSources)、[ScriptDomain](API-Host-ScriptDomain)、[ScriptGlobal](API-Host-ScriptGlobal) 和 [ScriptDatum](API-Host-ScriptDatum)。

## 本页目录

- [引擎与配置](#引擎与配置)
- [源与解析](#源与解析)
- [执行、模块与热补丁](#执行模块与热补丁)
- [脚本值与运行时对象](#脚本值与运行时对象)
- [CLR 互操作与回调](#clr-互操作与回调)
- [序列化、诊断与异常](#序列化诊断与异常)
- [使用边界](#使用边界)

## 引擎与配置

引擎入口点：

- [AuroraEngine](API-Host-AuroraEngine)
- [EngineOptions](API-Host-EngineOptions)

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
- [StringPoolingStrategy](API-Host-StringPoolingStrategy)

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

原始值与文本值：

- [StringValue](API-Host-StringValue)
- [NumberValue](API-Host-NumberValue)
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
- [BondingGetter](API-Host-BondingGetter)
- [ClrDatumDelegate](API-Host-ClrDatumDelegate)
- [ClrGetterDelegate](API-Host-ClrGetterDelegate)
- [ScriptFunctionDelegate](API-Host-ScriptFunctionDelegate)
- [ScriptMethodDelegate](API-Host-ScriptMethodDelegate)

扩展辅助：

- [Extended](API-Host-Extended)

## 序列化、诊断与异常

类型化文档：

- [AuroraTypedDocument](API-Host-AuroraTypedDocument)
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

- 大多数宿主集成可以完全使用 `AuroraEngine`、`EngineOptions`、`ScriptDomain`、`ScriptSources`、`ScriptGlobal` 和 `ScriptDatum` 构建。
- `Runtime.Types`、原始委托和解析器实现类型面向高级集成。使用它们时，宿主负责线程安全、对象生命周期和兼容性验证。
- 有关将这些类型组合在一起的端到端示例，参见 [宿主集成](Host-Integration)；有关编译模式权衡，参见 [性能与基准测试](Performance-and-Benchmarks)。
