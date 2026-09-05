### AuroraScript.JIT 4.0.0

- [文档首页](Home)

### 入门

- [快速入门](Getting-Started)
- [语言指南](Language-Guide)
- [实用手册](Cookbook)

### 语言

- [类型与强类型](Types-and-Strong-Typing)
- [Native 函数](Native-Functions)
- [Typed Document (TDoc)](Typed-Document)
- [Special Values](API-Special-Values)

### 脚本 API

- [脚本 API 参考](API-Script-Reference)
- [API 参考总入口](API-Reference)
- 核心值
  - [Object](API-Object)
  - [Array](API-Array)
  - [String](API-String)
  - [Number](API-Number)
  - [Boolean](API-Boolean)
  - [Date](API-Date)
  - [Error](API-Error)
  - [global](API-global)
- 类型化数组
  - [Int8Array](API-Int8Array)
  - [UInt8Array](API-UInt8Array)
  - [Int16Array](API-Int16Array)
  - [UInt16Array](API-UInt16Array)
  - [Int32Array](API-Int32Array)
  - [UInt32Array](API-UInt32Array)
  - [Int64Array](API-Int64Array)
  - [UInt64Array](API-UInt64Array)
  - [Float32Array](API-Float32Array)
  - [Float64Array](API-Float64Array)
  - [BooleanArray](API-BooleanArray)
- 集合、文本与路径
  - [HashMap](API-HashMap)
  - [StringBuffer](API-StringBuffer)
  - [Regex](API-Regex)
  - [Path](API-Path)
  - [Proxy](API-Proxy)
- 序列化
  - [JSON](API-JSON)
  - [TDoc](API-TDoc)
- 运行时工具
  - [Math](API-Math)
  - [Env](API-Env)
  - [Conv8](API-Conv8)
  - [console](API-console)
  - [HotPatch](API-HotPatch)
- 可选模块
  - [fs](API-fs)
  - [http](API-http)

### 宿主集成

- [宿主集成](Host-Integration)
- [宿主原生导出](Host-Native-Exports)
- [.NET 宿主 API 参考](API-Host-Reference)
- 引擎与执行
  - [AuroraEngine](API-Host-AuroraEngine)
  - [EngineOptions](API-Host-EngineOptions)
  - [ScriptDomain](API-Host-ScriptDomain)
  - [ScriptContext](API-Host-ScriptContext)
  - [ScriptGlobal](API-Host-ScriptGlobal)
  - [ScriptModule](API-Host-ScriptModule)
  - [CompiledBlock](API-Host-CompiledBlock)
  - [CompilationMode](API-Host-CompilationMode)
  - [HotPatchType](API-Host-HotPatchType)
- 编译配置
  - [CompilerOptions](API-Host-CompilerOptions)
  - [CompilerOptionsBuilder](API-Host-CompilerOptionsBuilder)
  - [CompileBlockOptions](API-Host-CompileBlockOptions)
  - [RuntimeOptions](API-Host-RuntimeOptions)
  - [RuntimeOptionsBuilder](API-Host-RuntimeOptionsBuilder)
  - [OptimizationOptions](API-Host-OptimizationOptions)
  - [OptimizationOptionsBuilder](API-Host-OptimizationOptionsBuilder)
  - [OptimizeOptions](API-Host-OptimizeOptions)
  - [OutputOptions](API-Host-OutputOptions)
  - [OutputOptionsBuilder](API-Host-OutputOptionsBuilder)
- 源解析
  - [IScriptSourceResolver](API-Host-IScriptSourceResolver)
  - [ScriptSources](API-Host-ScriptSources)
  - [ScriptSource 与引用](API-Host-ScriptSource)
  - [ScriptSourceReference](API-Host-ScriptSourceReference)
  - [ScriptSourceQuery](API-Host-ScriptSourceQuery)
  - [ScriptResolveContext](API-Host-ScriptResolveContext)
  - [FileScriptSourceResolver](API-Host-FileScriptSourceResolver)
  - [FileSystemScriptSourceResolver](API-Host-FileSystemScriptSourceResolver)
  - [MemorySource](API-Host-MemorySource)
  - [MemorySourceResolver](API-Host-MemorySourceResolver)
  - [CompositeScriptSourceResolver](API-Host-CompositeScriptSourceResolver)
  - [SourceSpan](API-Host-SourceSpan)
- Native 导出
  - [AuroraNativeTypeAttribute](API-Host-AuroraNativeTypeAttribute)
  - [AuroraNativeReceiverAttribute](API-Host-AuroraNativeReceiverAttribute)
  - [AuroraExportAttribute](API-Host-AuroraExportAttribute)
  - [AuroraExportValueKind](API-Host-AuroraExportValueKind)
  - [AuroraParamAttribute](API-Host-AuroraParamAttribute)
  - [AuroraGeneratedExportAttribute](API-Host-AuroraGeneratedExportAttribute)
  - [AuroraGeneratedConstantAttribute](API-Host-AuroraGeneratedConstantAttribute)
  - [MatchFailure](API-Host-MatchFailure)
  - [MatchLevel](API-Host-MatchLevel)
  - [IAuroraNativeInstance](API-Host-IAuroraNativeInstance)
  - [INativeTypedDocument](API-Host-INativeTypedDocument)
  - [AuroraNativeObject](API-Host-AuroraNativeObject)
  - [AuroraNativeObjectAttribute](API-Host-AuroraNativeObjectAttribute)
- 运行时值
  - [ScriptDatum](API-Host-ScriptDatum)
  - [ValueKind](API-Host-ValueKind)
  - [ScriptObject](API-Host-ScriptObject)
  - [ScriptArray](API-Host-ScriptArray)
  - [ScriptType](API-Host-ScriptType)
  - [TypeAccess](API-Host-TypeAccess)
  - [ObjectFlags](API-Host-ObjectFlags)
  - [NumberValue](API-Host-NumberValue)
  - [Int64Value](API-Host-Int64Value)
  - [UInt64Value](API-Host-UInt64Value)
  - [StringValue](API-Host-StringValue)
  - [BooleanValue](API-Host-BooleanValue)
  - [NullValue](API-Host-NullValue)
  - [ScriptDate](API-Host-ScriptDate)
  - [ScriptError](API-Host-ScriptError)
  - [ScriptHashMap](API-Host-ScriptHashMap)
  - [ScriptRegex](API-Host-ScriptRegex)
  - [ScriptProxy](API-Host-ScriptProxy)
  - [StringBuffer](API-Host-StringBuffer)
  - [ScriptEnumerator](API-Host-ScriptEnumerator)
  - [ScriptFunctionDelegate](API-Host-ScriptFunctionDelegate)
  - [ScriptMethodDelegate](API-Host-ScriptMethodDelegate)
  - [ClosureFunction](API-Host-ClosureFunction)
- CLR 互操作
  - [ClrMarshaller](API-Host-ClrMarshaller)
  - [ClrType](API-Host-ClrType)
  - [ClrTypeRegistry](API-Host-ClrTypeRegistry)
  - [ClrInstanceObject](API-Host-ClrInstanceObject)
  - [ClrDatumDelegate](API-Host-ClrDatumDelegate)
  - [ClrGetterDelegate](API-Host-ClrGetterDelegate)
  - [BondingFunction](API-Host-BondingFunction)
  - [BondingGetter](API-Host-BondingGetter)
- 宿主 TDoc
  - [AuroraTypedDocument](API-Host-AuroraTypedDocument)
  - [TypedDocumentSerializer](API-Host-TypedDocumentSerializer)
  - [TypedDocumentInput](API-Host-TypedDocumentInput)
  - [TypedDocumentOutput](API-Host-TypedDocumentOutput)
  - [TypedDocumentOptions](API-Host-TypedDocumentOptions)
  - [TypedDocumentException](API-Host-TypedDocumentException)
- 内置模块
  - [BuiltInModules](API-Host-BuiltInModules)
  - [BuiltInModulesBuilder](API-Host-BuiltInModulesBuilder)
  - [BuiltInModuleDefinition](API-Host-BuiltInModuleDefinition)
- 序列化与调试
  - [ScriptJsonSerializer](API-Host-ScriptJsonSerializer)
  - [StandardScriptJsonSerializer](API-Host-StandardScriptJsonSerializer)
  - [DebuggerScriptSerializer](API-Host-DebuggerScriptSerializer)
- 异常与诊断
  - [异常与诊断](API-Host-Exceptions)
  - [AuroraException](API-Host-AuroraException)
  - [AuroraCompilationException](API-Host-AuroraCompilationException)
  - [AuroraCompilationDiagnostic](API-Host-AuroraCompilationDiagnostic)
  - [AuroraRuntimeException](API-Host-AuroraRuntimeException)
  - [AuroraStackTrace](API-Host-AuroraStackTrace)
  - [Extended](API-Host-Extended)

### 工具

- [工具链](Tooling)
- [语言服务器](Tooling-Language-Server)
- [MCP 服务器](Tooling-MCP)
- [Visual Studio](Tooling-Visual-Studio)

### 项目

- [性能与基准测试](Performance-and-Benchmarks)
- [故障排查与安全边界](Troubleshooting-and-Security)
- [开发、测试与贡献](Development-and-Testing)
- [迁移至 4.0](Migration-to-4.0)
