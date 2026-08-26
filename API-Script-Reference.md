# 脚本 API 参考

适用于 **AuroraScript.JIT 4.0.0**。

[API 参考](API-Reference) · [语言指南](Language-Guide)

以下每个条目都链接到单个对象的专用页面，而非指向摘要文章的某一节。每个页面都会记录该对象的构造函数、静态成员和实例成员，包括参数、返回值、边界行为以及一个最小的 AuroraScript 示例。

## 本页目录

- [核心值与对象](#core-values-and-objects)
- [类型化数组](#typed-arrays)
- [集合、文本与路径](#collections-text-and-paths)
- [序列化与类型化文档](#serialization-and-typed-documents)
- [运行时与实用工具](#runtime-and-utilities)

## 核心值与对象

| 对象 | 用途 |
| --- | --- |
| [Object](API-Object) | 对象创建、比较与复制。 |
| [Array](API-Array) | 可增长的通用数组。 |
| [String](API-String) | 文本转换与处理。 |
| [Number](API-Number) | 数值转换、常量与解析。 |
| [Boolean](API-Boolean) | 布尔转换与常量。 |
| [Date](API-Date) | 日期与时间值。 |
| [Error](API-Error) | 脚本错误值。 |

## 类型化数组

类型化数组是固定长度、紧凑存储的数组，元素类型在构造时确定。它们以牺牲 [Array](API-Array) 的灵活性为代价，换取紧凑存储与可预测的数值行为。

有符号整数元素：

| 对象 | 元素类型 |
| --- | --- |
| [Int8Array](API-Int8Array) | 有符号 8 位整数。 |
| [Int16Array](API-Int16Array) | 有符号 16 位整数。 |
| [Int32Array](API-Int32Array) | 有符号 32 位整数。 |
| [Int64Array](API-Int64Array) | 有符号 64 位整数。 |

无符号整数元素：

| 对象 | 元素类型 |
| --- | --- |
| [UInt8Array](API-UInt8Array) | 无符号 8 位整数。 |
| [UInt16Array](API-UInt16Array) | 无符号 16 位整数。 |
| [UInt32Array](API-UInt32Array) | 无符号 32 位整数。 |
| [UInt64Array](API-UInt64Array) | 无符号 64 位整数。 |

其他元素类型：

| 对象 | 元素类型 |
| --- | --- |
| [Float64Array](API-Float64Array) | 双精度浮点数。 |
| [BooleanArray](API-BooleanArray) | 布尔值。 |

## 集合、文本与路径

| 对象 | 用途 |
| --- | --- |
| [HashMap](API-HashMap) | 键值集合。 |
| [StringBuffer](API-StringBuffer) | 增量式字符串构建。 |
| [Regex](API-Regex) | 正则表达式值。 |
| [Path](API-Path) | 支持协议的路径值。 |

## 序列化与类型化文档

| 对象 | 用途 |
| --- | --- |
| [JSON](API-JSON) | JSON 解析与序列化。 |
| [TDoc](API-TDoc) | 类型化文档的读取与写入；文本语法请参阅 [TDoc 格式](Typed-Document)。 |

## 运行时与实用工具

| 对象 | 用途 |
| --- | --- |
| [Math](API-Math) | 数学常量与函数。 |
| [console](API-console) | 输出与命名计时。 |
| [Proxy](API-Proxy) | 动态对象访问拦截。 |
| [HotPatch](API-HotPatch) | 运行时模块更新。 |
| [global](API-global) | 当前 `ScriptDomain` 的全局执行对象。 |
| [$state 与 $args](API-Special-Values) | 编译器提供的上下文值，而非构造函数。 |

## 说明

- 类型名、成员名与代码标识符均按运行时暴露的形式书写，因此示例可直接复制使用，无需修改。
- AuroraScript 并非 ECMAScript 实现：无论 JavaScript 引擎会提供什么，此处文档化的成员才是保证存在的。
- 宿主可添加或限制全局对象；全局对象的填充方式请参阅 [宿主集成](Host-Integration)。
