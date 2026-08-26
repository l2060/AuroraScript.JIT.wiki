# 性能与基准测试

运行可复现的基准测试，对比文档基线，并优化已测量的热路径。

适用于 **4.0.0**。

[首页](Home) · [语言指南](Language-Guide)

<details>
<summary>本页目录</summary>

- [运行基准测试](#running-benchmarks)
- [TDoc 热路径基线](#tdoc-hot-path-baseline)
- [已记录的热路径结果](#recorded-hot-path-results)
- [编写建议](#writing-recommendations)
- [后续步骤](#next-steps)

</details>

## 运行基准测试

统一基准测试项目位于 `benchmark/`，覆盖运行时热路径与编译器流水线。

```bash
# 快速冒烟检查
dotnet run --project benchmark/Benchmark.csproj -c Release -- --smoke

# 写入简单 CSV 对比
dotnet run --project benchmark/Benchmark.csproj -c Release -- --compare

# 运行完整 BenchmarkDotNet 套件
dotnet run --project benchmark/Benchmark.csproj -c Release
```

使用上述命令运行冒烟检查、简单 CSV 对比或完整 BenchmarkDotNet 套件。

覆盖范围包括域创建、空调用、函数调用、模块调用、闭包调用、对象、数组、HashMap、字符串、JSON、TDoc、Regex、CLR 互操作，以及词法分析器、解析器、发射器、单/多模块编译与 `CompileBlock`。

TDoc 基准测试覆盖原始类型读写、普通嵌套对象读写、通用 `Array`、`Int32Array` 与宽对象读取，用于跟踪解析器热路径、普通对象写入与打包数组分配回归。

```bash
dotnet run --project benchmark/Benchmark.csproj -c Release -- --filter "*TypedDocument*"
```

## TDoc 热路径基线

以下结果来自 2026-08-20 在 Release/net10.0 上运行的 BenchmarkDotNet `ShortRun`：Windows 11、Intel Xeon W-2235、.NET SDK 10.0.400、Runtime .NET 10.0.11。`ShortRun` 用于回归对比，而非跨机器的绝对 SLA 保证。

| 基准测试 | 均值 | 分配 | 说明 |
| --- | ---: | ---: | --- |
| `SerializePrimitive` | 226.0 ns | 32 B | 结果字符串分配；无中间树 |
| `DeserializePrimitive` | 246.7 ns | 0 B | 流式扫描与直接绑定 |
| `SerializeNestedObject` | 1.289 µs | 296 B | 规范文本与结果字符串 |
| `DeserializeNestedObject` | 2.410 µs | 640 B | 构造目标脚本对象 |
| `SerializePackedInt32Array1024` | 144.817 µs | 20,360 B | 文本输出是主要分配 |
| `DeserializePackedInt32Array1024` | 168.155 µs | 4,192 B | 目标 `int[]`/打包数组 |
| `DeserializeGenericArray1024` | 178.815 µs | 32,992 B | 每个元素通用 `ScriptDatum` 存储 |
| `DeserializeWideObject256` | 371.489 µs | 16,608 B | 目标对象上 256 个属性 |

该表记录均值时间与托管分配。原始类型解析保持零分配；此处显示的对象与数组分配是返回的数据或输出文本，而非中间语法树。

## 已记录的热路径结果

以下结果来自 2026-08-15 在 Release/net10.0 上运行的 BenchmarkDotNet `ShortRun`。它们作为文档基线；不使用 `--filter` 运行可重新生成完整套件。

```bash
dotnet run --project benchmark/Benchmark.csproj -c Release -- \
  --filter "*FunctionCallLoop*" "*ModuleCallLoop*" "*NumericLoop*"
```

| 基准测试 | 规模 | 均值 | 分配 | 观察 |
| --- | ---: | ---: | ---: | --- |
| `NumericLoop` | 1,000 | 1.477 µs | 0 B | 数值局部变量与算术保持原生 CIL |
| `NumericLoop` | 10,000 | 13.483 µs | 0 B | 线性时间增长，循环无分配 |
| `FunctionCallLoop` | 1,000 | 82.668 µs | 0 B | 同模块数值调用使用原生特化 |
| `FunctionCallLoop` | 10,000 | 766.803 µs | 0 B | 复用调用帧；每次调用无上下文分配 |
| `ModuleCallLoop` | 1,000 | 122.591 µs | 0 B | 零分配跨模块泛型调用边界 |
| `ModuleCallLoop` | 10,000 | 1.186 ms | 0 B | 受控动态分派成本，每次调用无分配 |

该表记录文档热路径的均值与分配。六种情况在执行路径上均测得零托管分配。

环境为 BenchmarkDotNet `0.15.8`、Windows 11 `10.0.28000.2704`、Intel Core i7-13700KF、.NET SDK `10.0.400`、Runtime `.NET 10.0.11` 与 `ShortRun` 作业。基准测试复用预构建的宿主参数数组，因此 `Allocated` 仅反映实际执行路径。

## 编写建议

- 在热循环内缓存 `length`、模块常量与反复读取的属性。
- 对于已知长度的数值工作，使用打包数组而非通用 `Array`。
- 大量文本构建使用 `StringBuffer`，避免在循环中反复字符串拼接。
- 仅在确实需要持久化模块输出或调试符号时选择 `Persistence`；否则使用满足需求的最轻模式。
- 优化前先测量，之后同时运行功能测试与基准测试。

## 后续步骤

- [开发、测试与贡献](Development-and-Testing) 了解验证预期。
- [语言指南](Language-Guide) 了解性能友好模式。
