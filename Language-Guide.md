# 语言指南

学习 AuroraScript 核心语法、模块模型、运行时值与宿主全局声明。

适用于 **4.0.0**。

[首页](Home) · [脚本 API 参考](API-Script-Reference)

<details>
<summary>本页目录</summary>

- [模块与依赖](#modules-and-dependencies)
- [变量、函数与闭包](#variables-functions-and-closures)
- [对象、数组与内置值](#objects-arrays-and-built-in-values)
- [错误、诊断与输出](#errors-diagnostics-and-output)
- [宿主全局与声明文件](#host-globals-and-declaration-files)
- [后续步骤](#next-steps)

</details>

## 模块与依赖

每个可执行模块以 `@module(NAME);` 开头。`import` 消费模块导出，`include` 合并源码；路径由宿主的 Source Resolver 解析，而非脚本直接读取文件系统。

```aurorascript
// math.as
@module(MATH);

export func add(left, right) {
    return left + right;
}
```

```aurorascript
// main.as
@module(MAIN);
import math from "./math";

export func run() {
    return math.add(20, 22);
}
```

## 变量、函数与闭包

使用 `var` 声明可变局部变量，使用 `const` 声明不可重新赋值的绑定。函数可作为值传递并捕获外层局部变量；在热循环中，将反复读取的属性缓存到局部变量。

```aurorascript
func makeAdder(base) {
    return value => base + value;
}

var addTwenty = makeAdder(20);
return addTwenty(22); // 42
```

## 对象、数组与内置值

普通对象适合灵活属性，`Array` 适合异构集合。对于已知长度的数值循环，优先使用 `Int32Array`、`Float64Array`、`Int8Array` 或 `BooleanArray`。按对象查询详细成员请参阅 [脚本 API 参考](API-Script-Reference)。

```aurorascript
var profile = { name: "Aurora", enabled: true };
var scores = [20, 22];
scores.push(42);
return profile.name + ":" + scores.join(",");
```

## 错误、诊断与输出

当执行无法继续时使用 `throw new Error(message)`；预期的「未找到」结果通常应返回 `null` 或约定值。使用 `console.log` 与 `console.error` 输出由宿主收集的日志。

```aurorascript
func findPositive(values) {
    var item = values.find(value => value > 0);
    if (item == null) throw new Error("positive value is required");
    console.log("found", item);
    return item;
}
```

## 宿主全局与声明文件

通过 `ScriptGlobal` 由宿主注入的名称可在脚本中直接使用。为获得编辑器诊断与补全，添加对 Resolver 可见的独立 `@global();` 声明文件；使用 `declare const`、`declare var` 或 `declare func`，而非 `export declare`。

```aurorascript
@global();

declare const APP_NAME;
declare func HOST_ADD(left, right);
```

## 后续步骤

- [宿主集成](Host-Integration)：配置解析器、域、状态与 CLR 互操作。
- [Cookbook](Cookbook)：常见任务的完整小示例。
- [性能与基准测试](Performance-and-Benchmarks)：热路径模式与可复现测量。
- [TDoc Typed Document](Typed-Document)：保留日期、打包数组、路径及已注册 CLR/CIL 类型的数据格式。
