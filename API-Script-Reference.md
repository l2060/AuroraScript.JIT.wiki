# 脚本 API 参考

适用于 **AuroraScript.JIT 4.0.0**。

[API 参考](API-Reference) · [语言指南](Language-Guide)

下方每个条目均链接到对应对象的专用页面。各页面记录构造函数、静态成员、实例成员、参数、返回值、边界行为以及最小 AuroraScript 示例。请先阅读[语言指南](Language-Guide#字面量与类型构造)中的字面量拼写与类型构造说明。

## 本页内容

- [核心值与对象](#核心值与对象)
- [类型化数组](#类型化数组)
- [集合、文本与路径](#集合文本与路径)
- [序列化与类型化文档](#序列化与类型化文档)
- [运行时与工具](#运行时与工具)
- [可选原生模块](#可选原生模块)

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

类型化数组是固定长度、紧凑存储的数组，元素类型在构造时确定。它们以 [Array](API-Array) 的灵活性换取紧凑存储与可预测的数值行为。`typeof` 返回构造函数名称（`"Int8Array"`、`"UInt8Array"` 等），而非 `"object"` 或 `"array"`。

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
| [Float32Array](API-Float32Array) | 单精度浮点数。 |
| [Float64Array](API-Float64Array) | 双精度浮点数。 |
| [BooleanArray](API-BooleanArray) | 布尔值。 |

脚本语言没有单独的 `Unit`/`void` **值类型**。`void` 只是 [`native func`](Native-Functions) 的返回契约：直调语句不物化结果，动态调用观察到 `null`。普通函数写裸 `return;` 时返回正常的缺失值。

## 集合、文本与路径

| 对象 | 用途 |
| --- | --- |
| [HashMap](API-HashMap) | 键值集合。 |
| [StringBuffer](API-StringBuffer) | 增量字符串构建。 |
| [Regex](API-Regex) | 正则表达式值。 |
| [Path](API-Path) | 支持协议的路径值。 |

## 序列化与类型化文档

| 对象 | 用途 |
| --- | --- |
| [JSON](API-JSON) | JSON 解析与序列化。`typeof` 为 `"type"`。 |
| [TDoc](API-TDoc) | 类型化文档读写；文本语法见 [TDoc 格式](Typed-Document)。`typeof` 为 `"type"`。 |

## 运行时与工具

| 对象 | 用途 |
| --- | --- |
| [Math](API-Math) | 数学常量与函数。`typeof` 为 `"type"`。 |
| [Env](API-Env) | 单调时钟：`ticks()` 为 `int64`，`elapsedMs()` 为 `Number`。`typeof` 为 `"type"`。 |
| [Conv8](API-Conv8) | `UInt8Array` 二进制编解码。`typeof` 为 `"type"`。 |
| [console](API-console) | 输出与命名计时。`typeof` 为 `"type"`。 |
| [Proxy](API-Proxy) | 动态对象访问拦截。 |
| [HotPatch](API-HotPatch) | 运行时模块更新。`typeof` 为 `"type"`。 |
| [global](API-global) | 全局执行对象，提供显式名称模块查找与按路径键控的模块注册表。 |
| [Special Values](API-Special-Values) | `null` 字面量以及编译器提供的上下文值，而非构造函数。 |

## 可选原生模块

这些 API 是导入模块，而非全局对象。宿主必须通过 `EngineOptions.Packages` 显式启用各项能力；默认集合为空。

| 模块 | 导入 | 用途 |
| --- | --- | --- |
| [fs](API-fs) | `import fs from "fs";` | 文本、字节、路径检查、目录、复制、移动与删除操作。 |
| [http](API-http) | `import http from "http";` | 缓冲式同步 HTTP 与异步 error-first 回调请求。 |

即使启用了原生 `fs` 模块，像 `./fs` 这样的相对导入仍属于项目模块。

## 说明

- 类型名、成员名与代码标识符必须使用运行时暴露的拼写；示例可直接复制使用。
- AuroraScript 不是 ECMAScript 实现。无论其他 JavaScript 引擎提供什么，此处列出的成员才是受保证的。
- 宿主可添加或限制全局值；全局注入见[宿主集成](Host-Integration)。
- 原生文件系统与 HTTP API 是宿主选择的能力；仅导入无法在运行时启用它们。
