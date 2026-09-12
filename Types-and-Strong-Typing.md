# 类型与强类型

`export type` 自定义形状、内置类型注解、编译器流分析与原生优化路径。

适用于 **4.0.0**。

[首页](Home) · [语言指南](Language-Guide) · [Native 函数](Native-Functions)

> [!NOTE]
> AuroraScript 仍是**动态脚本语言**。类型语法主要服务于编译器优化与边界检查，不会在运行时插入结构扫描或强制静态类型系统。

<details>
<summary>本页目录</summary>

- [概述](#概述)
- [运行时类型模型](#运行时类型模型)
- [自定义类型（`export type`）](#自定义类型export-type)
- [内置类型注解](#内置类型注解)
- [方法类型（`type Name(...)`）](#方法类型type-name)
- [`int32` 约束与整数存储](#int32-约束与整数存储)
- [`int64` / `uint64` 精确整数](#int64--uint64-精确整数)
- [强类型路径（流分析）](#强类型路径流分析)
- [与 Native 函数的关系](#与-native-函数的关系)
- [限制与常见误区](#限制与常见误区)
- [示例](#示例)
- [后续步骤](#后续步骤)

</details>

## 概述

AuroraScript 在源码层**不要求**每个变量都写类型。编译器通过 **flow 分析** 推断稳定值的表示方式；作者可以在关键位置用类型语法帮助编译器：

| 机制 | 作用 |
| --- | --- |
| `export type` | 声明 compile-time 对象形状，授予字段原生推导 |
| `Number p`、`Boolean b`、`int32 i` 等参数 | 内置类型或 `int32` 约束的精确参数/返回契约 |
| `value as Type` | 运行时精确断言（内置类型 / `int32`）或授予形状（自定义类型） |
| `func f() Number` | 声明返回类型，对动态返回值做精确检查 |
| `type Handler(Type value) ReturnType;` | 声明方法调用契约、参数推断与原生闭包直调条件 |
| [`native func`](Native-Functions) | 显式函数 ABI，固定入口/出口 |

三者配合可在不牺牲动态语义的前提下，获得无分配数值循环与更安全的边界。

## 运行时类型模型

每个值在运行时仍有 kind（`number`、`string`、`object`、`array` 等）。`typeof` 报告类型名字符串；packed array 与部分内置对象报告构造函数名（如 `"Int32Array"`、`"Path"`），而非 `"object"`。

运行时 kind 表与 `typeof` 示例见 [语言指南 · 类型模型（概要）](Language-Guide#类型模型概要)。宿主侧对应 `ScriptDatum.TypeOf` / `ValueKind`。

## 自定义类型（`export type`）

`export type` 声明 **compile-time 形状（shape）**。它**不改变**弱类型对象模型，**不插入**运行时结构校验。

### 语法

```aurorascript
@module(MODELS);

export type Point {
    Number x;
    Number y;
}

export type Rect {
    Point origin;
    Number width;
    Number height;
}
```

- 仅模块作用域；字段类型为内置类型名或其它已声明 shape。
- 仅 **`export type`** 可通过模块别名在外部引用（如 `models.Point`）。
- 模块内未导出的 `type Internal { ... }` 对外不可见。

### 授予形状（grant）

当值被**授予**某 shape 后，编译器将已知字段视为对应原生类型，属性读取可走快速路径：

| 授予方式 | 示例 |
| --- | --- |
| 参数 | `func add(Point p) Number { return p.x + p.y; }` |
| `as` 断言 | `var p = value as Point;` |
| 声明返回 | `func origin() Point { return { x: 1, y: 2 }; }` |
| 对象字面量 | `sumPoint({ x: 2, y: 3 })` 在参数为 `Point` 时自动授予 |

局部变量仅在**所有分支**赋予同一 shape 时保留形状；混合分支会擦除 compile-time 事实。

### 嵌套与导入

```aurorascript
// models.as
export type Point { Number x; Number y; }

// main.as
import models from "./models";

func distance(models.Point p) Number {
    return p.x * p.x + p.y * p.y;
}
```

- 嵌套字段（如 `rect.origin.x`）继续推导，运行时仍是普通对象。
- **环形 shape**（自引用或相互引用）同样允许；编译器仍不在运行时校验自定义 shape 的字段完整性。

```aurorascript
export type Node {
    Number value;
    Node next;
}

export func tailValue(Node node) Number {
    return node.next.value;
}
```

```aurorascript
export type Left { Number value; Right other; }
export type Right { Number value; Left other; }
```

- `models.Point` 是 **compile-time 限定符**，不能作为值（`return models.Point` 编译失败）。
- `models.add`、`models.originX` 等普通导出仍正常访问。

### 运行时行为

自定义 shape **不做**运行时字段完整性或类型匹配检查：

- 缺字段或错误类型字段按普通弱类型 coercion 处理（例如算术可能得 `NaN`）。
- 仅内置 `CheckedType`（`Number`、`Boolean`、packed array 等）在参数、`as` 与声明返回处做**精确运行时检查**。Packed array 检查可空：`null as Float64Array` 得到 `null`，声明为 packed 的参数上字面量 `null` 无需 `as`。

## 内置类型注解

### 参数与返回

```aurorascript
export func add(Number a, Number b) Number {
    return a + b;
}

export func increment(value) {
    var n = value as Number;
    return n + 1;
}
```

- `Number`、`Boolean`、`String`、通用 `Array`、packed array 等可用于参数与返回声明。
- 传入不兼容值时，运行时抛出 `AuroraRuntimeException`（精确检查）。
- 声明返回 `Number` 但返回动态不兼容值时同样失败；裸 `return;` 返回 `null`，与 `Number` 不兼容。
- `void` 可作为 [`native func`](Native-Functions) 或方法类型的返回契约，不能写在普通 `func`、参数、字段或 `as` 上。

### `as` 断言

```aurorascript
var bytes = payload as UInt8Array;
var n = value as Number;
var p = value as Point;  // 授予 shape，非运行时扫描
```

- 内置类型：`as Number`、`as Int32Array` 等做精确运行时检查。
- 自定义 shape：`as Point` 授予 compile-time 形状，不验证对象结构。

## 方法类型（`type Name(...)`）

`type` 后接参数列表时声明编译期方法类型；后接成员块时声明对象形状。`func` 仅定义可执行函数体。方法类型不创建模块属性，也不能作为运行时值读取。

```aurorascript
type Callback();
export type Predicate(Number value, Array items) Boolean;

func apply(Predicate predicate, Number value, Array items) Boolean {
    return predicate(value, items);
}

return apply((x, items) => items.length > x, 1, [1, 2]);
```

- `type Callback();` 是弱方法类型，保留动态调用与返回行为。
- 完整强签名在编译期验证参数个数、显式参数/返回声明和调用约定。
- 强方法类型为 lambda 参数与返回值提供上下文类型推断。
- 兼容的非捕获 lambda 或具名函数可缓存强类型委托，并在调用点通过类型守卫后直接调用原生入口。
- 捕获 lambda、弱方法类型或无法证明兼容的实参使用普通 `ScriptDatum` 闭包入口。
- 只有 `export type` 可通过模块别名在外部签名中引用；未导出方法类型仅限本模块。
- `@global()` 声明文件使用 `declare type Callback(...);` 声明宿主提供的方法类型。该名称对项目内所有模块可见，无需导入即可作为参数或返回类型使用，并与模块内方法类型享有相同的强类型与直调优化；同名模块内声明优先。

## `int32` 约束与整数存储

小写 `int32` 是**数值约束**，不是运行时类型或构造函数：`typeof` 仍为 `"number"`，`new int32` 无效。它出现在参数、返回、shape 字段和 `value as int32` 上。

检查边界（`as int32`、带类型的参数/返回）要求有限整数落在 `-2147483648..2147483647`，并拒绝负零、分数与 `NaN`。**检查边界不截断、不环绕。**

一旦值进入整数槽位，后续算术按 CLR `int` 环绕，编译器**不会**因可能溢出而提升为 `Number`：

| 来源 | 行为 |
| --- | --- |
| 无后缀整数字面量 | `var i = 1;` 推断为 `int32`；`i++` 仍为 `int` |
| `int32` 参数/字段/返回、`as int32` | 保持 32 位存储 |
| `Int32Array` 元素、有符号位运算 | 视为整数来源 |
| `+`、`-`、`*`、`%` 以及由它们构成的临时式 | `currentX - 1` 仍是 `int32`，可直接传入 `int32` 参数 |
| `/`、`>>>`、分数或 `Number` 赋值 | 结果为 `Number`（`double`） |

整数槽位存不下负零或 `NaN`，因此 `-14 % 7` 是 `0`，`x % 0` 抛运行时错误。需要脚本取余语义时，给任一操作数 `Number` 存储（例如 `7D`）。

`/` 始终是浮点除法。当商本来就是整数时，用断言固定槽位，**不要**包一层 `Math.floor`（它仍返回 `Number`，还会掩盖除不尽）：

```aurorascript
var currentX = current % width;
var currentY = ((current - currentX) / width) as int32;
```

`as` 的优先级高于 `/`，必须加括号，否则 `a / b as int32` 会解析成 `a / (b as int32)`。

## `int64` / `uint64` 精确整数

小写 `int64` 与 `uint64` 是**一等运行时整数**，不是 `Number` 别名：`typeof 1L` 为 `"int64"`，`typeof 1UL` 为 `"uint64"`。`new int64` / `new uint64` 无效。它们占用 `ScriptDatum` 的独立存储标签，宿主工厂为 `ScriptDatum.FromInt64` / `FromUInt64`。

| 拼写 | 范围 | 后缀 |
| --- | --- | --- |
| `int64` | `-9223372036854775808..9223372036854775807` | `L` / `l` |
| `uint64` | `0..18446744073709551615` | `UL` / `LU`（大小写不敏感） |

超出范围的后缀字面量（如 `9223372036854775808L`）是编译错误。

**同类型** `+`、`-`、`*`、`/`、`%`、移位、按位运算和自增按 CLR `long`/`ulong` 环绕。与 `int32` 不同，同类型 `/` 是**整数除法**（`MinValue / -1L` 环绕为 `MinValue`）。与 `Number` 或另一种 64 位符号性混合会得到 `Number`，因此 `1L + 1UL` 和 `max + 0` 是 double。`int64` 上的 `>>>` 得到 `uint64`；`uint64` 的 `>>` 是逻辑右移。

检查边界（`as int64`、带类型的参数/返回）接受匹配种类、能精确落入范围的 `Number`，以及另一种 64 位种类且幅值合适的值；**不截断**。声明为 `Number` 的参数会拒绝 `int64` 实参。

对象属性键保留精确 64 位身份，包括超过 `Number.MAX_SAFE_INTEGER` 的相邻整数。持久化用 `tdoc Int64` / `tdoc UInt64` 或 packed `Int64Array` / `UInt64Array`。JSON 把安全整数范围内的整数解析为 `Number`，更宽的精确整数解析为 `int64`/`uint64`。

```aurorascript
var max = 9223372036854775807L;
var umax = 18446744073709551615UL;
return [
    typeof max,          // "int64"
    max + 1L,            // 环绕为 MinValue
    umax + 1UL,          // 0UL
    1L + 1UL,            // Number 2
    tdoc Int64 9007199254740993
];
```

冻结自有原型上的 `toString` 不走对象默认实现：无参为不变区域性十进制；`toString(16)` 格式化全部 64 位大写十六进制；其它进制仍选十进制。精确 64 位值从不经 `Number`/`double` 再格式化。Number 的 `toString` 仍用当前区域性，十六进制走历史 Int32 规则。

单调时钟见 [Env](API-Env)：`Env.ticks()` 返回 `int64`。

## 强类型路径（流分析）

编译器在能证明语义安全时，将稳定值保持在 **原生 CIL 表示**（`double`、`bool`、`int`、packed 存储），避免 `ScriptDatum` 装箱。

**保留快速路径：**

- 单一种类的数值/boolean 局部变量与循环归纳变量
- 已知 packed array 局部变量及直接索引
- 已授予 shape 的字段读取（如 `p.x` 为 `Number`）
- 同模块内证明兼容的 [`native func`](Native-Functions) 调用
- 模块级 `context name as NativeType;`：每个使用该名称的函数入口加载一次 `UserState` 并缓存为 CLR 实例

**回退到动态路径：**

- 值存入通用 `object`、经未知属性读取、传给未知宿主回调
- 以不相关 kind 重新赋值
- packed array 放入 object 后再读回（擦除元素类型）

```aurorascript
func sum(values) {
    var total = 0;
    var count = values.length;
    for (var i = 0; i < count; i++) {
        total += values[i];
    }
    return total;
}
```

编写建议与基准数据见 [性能与基准测试](Performance-and-Benchmarks#强类型路径与分配)。

## 与 Native 函数的关系

- **流分析**优化函数**内部**局部变量与运算。
- **`export type`** 优化**对象字段**读取的 compile-time 事实。
- **`native func`** 优化**函数入口/出口与跨模块调用** ABI。

三者可组合：带 `Point` 参数的 `native func` 可在 `$native` 中对 `p.x + p.y` 发射原生算术（见引擎测试 `PointFieldArithmeticEmitsNativeKernel`）。

## 限制与常见误区

| 限制 | 说明 |
| --- | --- |
| 类型非值 | 不能把 `models.Point` 当作运行时对象或构造函数 |
| 非导出不可导入 | 跨模块须使用 `export type` |
| 非静态类型系统 | 错误 shape 的对象不会在运行时因「不是 Point」而拒绝 |
| 与 TDoc 分工 | 持久化精确 64 位等场景用 [TDoc](Typed-Document)；shape 用于 compile-time 优化 |
| 与 `native func` 分工 | 需要固定 ABI 或不可热补丁时用 [Native 函数](Native-Functions) |
| `int32` 检查 vs 算术 | `as int32` 与带类型的边界不截断；进入槽位后的 `+`/`-`/`*`/`%` 按 CLR `int` 环绕 |
| `int64`/`uint64` 混运算 | 同类型环绕；与 `Number` 或另一种符号性混合得到 `Number` 并可能丢失精度 |

> [!TIP]
> 4.0 已移除 `@directCall` 函数注解。请用 `native func` 声明显式原生 ABI。

## 示例

### 自定义 shape + 跨模块

```aurorascript
// models.as
@module(MODELS);
export type Point { Number x; Number y; }
export func add(Point p) Number { return p.x + p.y; }

// main.as
@module(APP);
import models from "./models";

export func run(value) Number {
    var p = value as models.Point;
    return models.add(p);
}
```

### 嵌套 shape

```aurorascript
export type Rect {
    Point origin;
    Number width;
}

export func left(Rect rect) Number {
    return rect.origin.x;
}
```

### shape + native 内核

```aurorascript
export type Point { Number x; Number y; }

native func sumPoint(Point p) Number {
    return p.x + p.y;
}

export func run() Number {
    return sumPoint({ x: 2, y: 3 });
}
```

### 环形 shape（链表）

```aurorascript
export type Node {
    Number value;
    Node next;
}

export func walk(Number total, Node node) Number {
    if (node == null) return total;
    return walk(total + node.value, node.next);
}
```

### 整数索引与整商

```aurorascript
native func heuristic(int32 x, int32 y) Number {
    return x + y;
}

export func neighbor(int32 current, int32 width) Number {
    var currentX = current % width;
    var currentY = ((current - currentX) / width) as int32;
    return heuristic(currentX - 1, currentY);
}
```

## 后续步骤

- [语言指南](Language-Guide) — 模块、函数与字面量基础。
- [Native 函数](Native-Functions) — 显式 ABI 与热补丁限制。
- [性能与基准测试](Performance-and-Benchmarks) — 实测热路径与编写建议。
- [Typed Document (TDoc)](Typed-Document) — 序列化层类型保真。
