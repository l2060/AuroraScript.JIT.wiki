# AuroraScript 语言指南

学习 AuroraScript 的核心语法、模块模型、运行时值和宿主全局声明。

适用于 **4.0.0**。

[首页](Home) · [脚本 API 参考](API-Script-Reference)

这是一份完整的编写教程。AuroraScript 受 JavaScript 启发，并非 ECMAScript 实现；请使用本指南和 [脚本 API 参考](API-Script-Reference)，而非假设浏览器或 Node.js API。

深入阅读：[类型与强类型](Types-and-Strong-Typing) · [Native 函数](Native-Functions)

## 本页目录

- [源文件基础](#源文件基础)
- [模块与依赖](#模块与依赖)
- [执行上下文](#执行上下文)
- [变量、常量与作用域](#变量常量与作用域)
- [函数、方法与闭包](#函数方法与闭包)
- [字面量与类型构造](#字面量与类型构造)
- [类型模型（概要）](#类型模型概要)
- [对象、数组与内置值](#对象数组与内置值)
- [运算符与控制流](#运算符与控制流)
- [错误、诊断与输出](#错误诊断与输出)
- [宿主全局变量与声明文件](#宿主全局变量与声明文件)
- [Module 还是 CompileBlock？](#module-还是-compileblock)
- [后续步骤](#后续步骤)

## 源文件基础

AuroraScript 源使用 `//` 行注释和 `/* ... */` 块注释。标识符可以 ASCII 字母、`_`、`$` 或支持的 CJK 字符开头；首字符后允许数字。空白和换行分隔 token，但声明和表达式语句应以 `;` 结尾。

```aurorascript
// A comment can precede any declaration.
const greeting = "hello";
/* Block comments may span
   multiple lines. */
return greeting;
```

绑定使用 `var` 和 `const`；`let`、`class` 和仅 JavaScript 语法不属于本语言。`@name` 形式是编译器元数据或函数注解，而非普通函数调用。

## 模块与依赖

仅当宿主 API 或脚本 `global.getModule` 必须按名称检索模块时，才需要 `@module(NAME);`。`import` 消费模块导出，`include` 合并源；路径由宿主的 Source Resolver 解析，而非脚本直接读取文件系统。

```aurorascript
// math.as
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

`@module(NAME);` 应为第一个有效语句（注释和空行可在其前）。省略元数据时，模块为匿名。编译器不从文件名或路径推导默认名称。匿名模块可正常按路径导入，但只有显式命名的模块可通过宿主 `Execute`、`GetMethod` 或 `GetModule` 调用或脚本 `global.getModule` 找到。

显式名称是查找标签，而非模块标识。Source Resolver 解析后，规范化绝对文件路径或虚拟 `ScriptSourceReference.FullPath` 标识模块，用于图链接、初始化、导入和运行时注册。仅显式名称参与名称冲突检查，因此 `first/shared.as` 和 `second/shared.as` 等两个匿名文件可以共存。

`global.getModule("NAME")` 按显式名称返回已加载模块，无匹配命名模块时返回 `null`。它不会导入源。底层 `global.modules` 注册表仍仅按解析后的 `FullPath` 键控，因此普通依赖应继续使用 `import`。

`import` 将本地别名绑定到导出的模块对象。别名不是依赖的文件名或 `@module` 名称，且仅导出声明可见。`include` 不同：它将另一源文件合并到当前模块，而非创建模块对象。

从模块外读取或调用未导出的成员，结果为 `null`。点访问、下标访问和 spread 调用均遵循此规则；调用实参仍求值，隐藏函数体不会执行。普通 `null()` 调用仍然报错。

当前语法不提供命名导入花括号、default export 或通配符导入。请使用导入的模块对象及其导出成员。

两种形式必须出现在模块顶部，位于变量和函数之前。路径由宿主的 Source Resolver 解析；使用 `/` 并省略 `.as`，除非自定义扩展名需要：

```aurorascript
@module(REPORT);
include "./shared/format";
import math from "../math";

export func run(value) {
    return formatLabel(math.square(value));
}
```

`export` 仅在模块作用域使用。支持的导出声明为 `func`、`type`、`var`、`const` 和 `enum`；无 `export` 的辅助声明对模块私有。`export declare` 无效——宿主声明属于 `@global();` 文件。

保持模块初始化轻量。顶层初始化器在模块加载时运行，导出函数在调用时运行。优先提供小型导出 API 和私有辅助函数，而非导出每个中间值。

## 执行上下文

`context name;` 与 `context name as NativeType;` 在模块顶层为当前 `ScriptContext.UserState` 起别名。它们不是会话对象上的字段。同一模块可声明多个名称，全部指向同一实例；函数体内每个用到的名称各自缓存一份局部。

```aurorascript
@module(MAIN);
context bag;
context user as UserState;

export native func player() UserState {
    return user;
}

export func bagName() {
    return bag.name;
}
```

带 `as NativeType` 的名称在每个使用它的函数入口加载一次（`UserState` 字段 + `castclass`），随后走原生字段与方法。未标注类型的 `context` 保持动态属性访问。`as` 后的类型必须是已用 `WithNativeTypes` / `AddNativeType` 选出的 `[NativeType]`。`export native func player() UserState` 的 `$native` 入口返回 CLR `UserState`；已证明的调用点直接调用成员，只有 `$typed` 壳层才装箱为 `ScriptDatum`。上下文名不能 `export`；同名参数或局部会遮蔽它。语言不再提供 `$state`。

## 变量、常量与作用域

可变局部变量用 `var`，不可重新赋值的绑定用 `const`。函数可作为值传递并捕获外部局部变量；在热循环内将重复读取的属性缓存到局部变量。

```aurorascript
func makeAdder(base) {
    return value => base + value;
}

var addTwenty = makeAdder(20);
return addTwenty(22); // 42
```

每条语句声明一个名称。`var` 可重新赋值；`const` 在声明后阻止赋值，表示绑定不应改变：

```aurorascript
var total = 0;
const limit = 100;
var pending; // an uninitialized local starts as null

total = total + 1;
if (total < limit) pending = total;
```

不要写 JavaScript 风格的多声明如 `var a = 1, b = 2;`；使用独立语句。`const` 可持有可变对象，但绑定本身不能替换：

```aurorascript
const settings = { retries: 2 };
settings.retries = 3; // allowed: the object is mutable
// settings = {};     // compilation error: the const binding is fixed
```

编译器拒绝对常量的直接、复合和自增/自减赋值（`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `++`, `--`）。宿主启用模块常量内联时，模块级常量也可内联，减少重复模块读取。

作用域包括模块、函数根、嵌套块和 `catch` 块。同一作用域内重复名称会被拒绝。子块可遮蔽外部 `var`；不要遮蔽可见的 `const`，因为编译器会拒绝该声明。

解构从单个值绑定多个局部变量：

```aurorascript
var { name, age } = { name: "Aurora", age: 6 };
var [first, second, ...rest] = [1, 2, 3, 4];
return [name, age, first, second, rest.join(",")];
```

对象解构按属性名绑定；数组解构支持最终 rest 绑定。解构声明需要初始化器。

## 函数、方法与闭包

使用 `func` 定义命名函数体。类型可选；参数列表后的类型名声明返回契约。模块顶层热路径可写 [`native func`](Native-Functions)，必须带返回契约；无结果的过程写 `void`。声明为宿主 NativeType 的返回值在 `$native` 上就是该 CLR 类型。

```aurorascript
func clamp(value, minimum, maximum) {
    if (value < minimum) return minimum;
    if (value > maximum) return maximum;
    return value;
}

func label(value = "unknown") {
    return `value=${value}`;
}

return label(clamp(42, 0, 10)); // "value=10"
```

`type` 后接参数列表时声明编译期方法类型，不创建运行时值；后接成员块时声明对象形状：

```aurorascript
type Callback();
export type Predicate(Number value, Array items) Boolean;

func apply(Predicate callback, Number value, Array items) Boolean {
    return callback(value, items);
}

return apply((x, items) => items.length > x, 1, [1, 2]);
```

无参数和返回类型的声明是弱方法类型，调用保持动态行为。完整强签名会验证调用约定和参数，向 lambda 提供上下文类型，并为兼容的非捕获 lambda 或具名函数生成受保护的原生直调入口；捕获闭包或无法证明兼容的调用使用普通动态闭包入口。

参数可有默认表达式。rest 参数以 `...` 开头，必须为最后一个，并收集剩余参数：

```aurorascript
func sum(first, ...rest) {
    var total = first;
    for (var value in rest) total += value;
    return total;
}
```

函数是值，因此可存入变量、传给 API 或赋给对象属性。对象「方法」就是函数值属性；应显式定义，而非使用方法简写：

```aurorascript
var operations = {
    add: (left, right) => left + right,
    format: value => `#${value}`,
};

return operations.format(operations.add(20, 22)); // "#42"
```

短回调使用箭头 lambda。单参数可省略括号；多参数、默认值或块体使用括号：

```aurorascript
var increment = value => value + 1;
var add = (left, right = 0) => left + right;
var block = value => { return value * 2; };
```

Lambda 可捕获外部作用域变量。被捕获的绑定保持存活并观察后续赋值：

```aurorascript
func makeCounter(start) {
    var value = start;
    return () => { value++; return value; };
}

var next = makeCounter(10);
return [next(), next()]; // [11, 12]
```

热路径优化见 [类型与强类型](Types-and-Strong-Typing) 与 [Native 函数](Native-Functions)。

## 字面量与类型构造

核心值类型使用直接字面量。其他运行时类型用其文档化的构造函数或工厂创建。

| 值 | 脚本形式 | 详情 |
| --- | --- | --- |
| String | `'text'`, `"text"`, template string, or a block string starting with <code>|&gt; </code> | [String syntax](API-String#script-syntax) |
| Number | `42`, `3.14`, `6e2`, `10000D`, `1L`, `1UL`, `0xFFFF`, `100_00` | [Number syntax](API-Number#script-syntax) |
| Boolean | `true` or `false` | [Boolean syntax](API-Boolean#script-syntax) |
| Absence value | `null` | [Special Values](API-Special-Values#null) |
| General array | `[first, ...more]` | [Array literals](API-Array#array-literal-syntax) |
| Ordinary object | `{ name: "Aurora" }` | [Object literals](API-Object#object-literal-syntax) |
| Regex | `/pattern/flags` | [Regex literals](API-Regex#regex-literal-syntax) |

```aurorascript
var name = "Aurora";
var summary = `name=${name}, color=${0xFF}, count=${100_00}`;
var notes =
    |> one line
    |> another line
    ;
var record = { name, summary, values: [1, ...[2, 3]], enabled: true };
```

字符串可用单引号（`'text'`）或双引号（`"text"`）表示普通不可变文本。反引号模板从左到右求值 `${expression}`，块字符串每物理行以 `|> ` 开头，保留换行，并将 `${...}` 视为字面文本。转义与示例见 [String syntax](API-String#script-syntax)。

数值字面量为十进制整数或分数、指数形式如 `6.02e23`、十六进制如 `0xFFFF`，或带分隔符的十进制如 `100_00`。未加后缀的整数按范围推断为 `Int32` 或 `Int64`；`0xFFFF` 默认是整数。`10000D` 强制 double，`1L` 强制 `int64`，`1UL` 强制 `uint64`。分隔符必须在十进制数字之间；不支持二进制、八进制和 BigInt 字面量形式。无后缀整数局部与由它们构成的 `+`/`-`/`*`/`%` 按 CLR `int` 环绕。`int64`/`uint64` 同类型算术按 CLR `long`/`ulong` 环绕（含整数除法）；与 `Number` 或另一种符号性混合得到 double。脚本 `Number`/`int32` 的 `/` 仍是浮点除法；精确 32 位整商用 `((a - b) / c) as int32`（`as` 优先级高于 `/`）。见 [Number syntax](API-Number#script-syntax) 与 [int64 / uint64](Types-and-Strong-Typing#int64--uint64-精确整数)。

对没有通用脚本字面量的类型使用 `new`。常见示例：`new Date(value)`、`new Path(root, ...segments)`、`new HashMap(capacity)`、`new StringBuffer(initialValue)`、`new Error(message)`，以及固定长度 packed array 如 `new Int32Array(length)` 或 `new Float64Array(length)`。对通用数组，`new Array(length)` 创建 `length` 个实际 `null` 槽；仅需预留存储时使用 `Array.withCapacity(length)`。[Script API Reference](API-Script-Reference) 列出可用构造函数；[TDoc](API-TDoc#native-tdoc-literals) 也为 typed document 值提供 `tdoc` 字面量形式。实现 [`INativeTypedDocument`](API-Host-INativeTypedDocument) 的宿主 NativeType 可用 `tdoc Vec2 { ... }`、`tdoc Vec2 [ ... ]` 或 `tdoc Flag false` 直接构造。

## 类型模型（概要）

AuroraScript 在源级别可动态使用：变量声明通常不含类型注解。每个值仍有运行时 kind，编译器通过 flow 分析在证明安全时将稳定值保持为原生 CIL 表示。

核心运行时 kind：

| 种类 | 典型值 | 用途 |
| --- | --- | --- |
| `number` | `42`, `3.14` | 双精度脚本数字。未加后缀且能放入 `Int32` 的整数按整数存储。 |
| `int32` 约束 | `func index(int32 i) int32` | 精确有符号 32 位检查/ABI；`typeof` 仍为 `"number"`。详见 [类型与强类型](Types-and-Strong-Typing#int32-约束与整数存储)。 |
| `int64` | `1L`, `func id(int64 v) int64` | 精确有符号 64 位运行时整数；`typeof` 为 `"int64"`。 |
| `uint64` | `1UL`, `func id(uint64 v) uint64` | 精确无符号 64 位运行时整数；`typeof` 为 `"uint64"`。 |
| `string` | `'text'`, `"text"` | 不可变 UTF-16 文本。 |
| `boolean` | `true`, `false` | 真值。 |
| `null` | `null` | 缺失值。 |
| `object` | `{ ... }`, `Date`, `Path` | 带属性的对象。 |
| `array` | `[1, 2]` | 可增长异构集合。 |
| `function` | `func`, lambdas | 可调用值。 |
| `enum` | `enum Mode { A, B = 4 }` | 数值成员对象。 |
| packed arrays | `Int32Array`, `Float32Array`, `Float64Array`, … | 固定长度同构存储。 |

`typeof` 检查运行时类型名；packed array 报告构造函数名（如 `"Int32Array"`），不是 `"object"`：

```aurorascript
return [
    typeof 1,                // "number"
    typeof 1L,               // "int64"
    typeof new Int32Array(2), // "Int32Array"
];
```

**进一步阅读（语言专题）：**

- [类型与强类型](Types-and-Strong-Typing) — `export type` 自定义形状、参数/返回注解、`as` 断言、流分析与限制。
- [Native 函数](Native-Functions) — 显式原生 ABI 与直接调用。
- [性能与基准测试](Performance-and-Benchmarks) — 热路径实测与编写建议。

## 对象、数组与内置值

普通对象适合灵活属性，`Array` 适合异构集合。对已知长度的数值循环，优先 `Int32Array`、`Float32Array`、`Float64Array`、`Int8Array` 或 `BooleanArray`。详细成员按对象在 [Script API Reference](API-Script-Reference) 中查找。

```aurorascript
var profile = { name: "Aurora", enabled: true };
var scores = [20, 22];
scores.push(42);
return profile.name + ":" + scores.join(",");
```

标识符式属性名用点号，动态或非标识符键用方括号：

```aurorascript
var key = "name";
profile.enabled = false;
profile[key] = "AuroraScript";
delete profile.enabled;
return key in profile && profile.name;
```

通用数组可增长且可含混合 kind。方括号字面量创建通用数组；省略的元素为 `null`，`...value` 展开另一集合：

```aurorascript
var values = [1, , 3];
var copy = [...values, 4];
return [values.length, values[1], copy.length]; // [3, null, 4]
```

长度和元素 kind 已知时使用 packed array。所有 packed array 构造函数固定长度；不支持 `push` 或 `pop`。异构或可增长数据用 [Array](API-Array)，任意键查找用 [HashMap](API-HashMap)，重复文本追加用 [StringBuffer](API-StringBuffer)。

## 运算符与控制流

AuroraScript 支持算术、比较、逻辑、位运算、赋值、条件和成员运算符：

| 类别 | 运算符 |
| --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` |
| Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| Logical | `&&`, `||`, `!` |
| Bitwise and shift | `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `++`, `--` |
| Other | `? :`, `in`, `typeof`, `delete` |

`&&` 和 `||` 短路，所有条件使用 AuroraScript 真值规则。语法提供 `==` 和 `!=`；不支持 JavaScript 的 `===` 和 `!==` 写法。

使用常规条件与循环形式：

```aurorascript
if (ready) {
    start();
} else {
    wait();
}

while (queue.length > 0) {
    consume(queue.shift());
}

for (var i = 0; i < 10; i++) {
    console.log(i);
}

for (var key in profile) {
    console.log(key, profile[key]);
}
```

`for-in` 跟随值的迭代器：普通对象产生可枚举属性名，数组和 packed array 产生元素，字符串产生字符，`HashMap` 产生键。热索引循环前将频繁读取的 `length` 缓存到局部变量。

`break` 和 `continue` 仅适用于循环内。`return` 离开当前函数，`throw` 将控制转移到匹配的 `catch`：

```aurorascript
func readFirst(values) {
    try {
        if (values.length == 0) throw new Error("empty input");
        return values[0];
    } catch (error) {
        console.error(error);
        return null;
    } finally {
        console.log("read complete");
    }
}
```

`delete target` 在集合支持删除时移除对象属性或集合项。Packed array 元素不能删除。`debugger` 仅在包含调试序列点的构建中发出断点；否则可安全留在诊断代码中。

## 错误、诊断与输出

无法继续执行时使用 `throw new Error(message)`；预期的「未找到」结果通常应返回 `null` 或约定值。宿主收集的输出使用 `console.log` 和 `console.error`。

```aurorascript
func findPositive(values) {
    var item = values.find(value => value > 0);
    if (item == null) throw new Error("positive value is required");
    console.log("found", item);
    return item;
}
```

调用方无法继续时使用 `throw new Error(message)`。仅捕获可本地处理的错误；否则让错误带着脚本堆栈到达宿主。预期缺失时返回 `null` 或文档化结果对象，而非抛出。

`console.log` 和 `console.error` 是宿主收集的诊断，不能替代函数返回值。性能敏感循环中避免使用。

## 宿主全局变量与声明文件

通过 `ScriptGlobal` 注入的名称可在脚本中直接使用。为编辑器诊断和补全，添加 Resolver 可见的独立 `@global();` 声明文件；使用 `declare const`、`declare var`、`declare func` 或 `declare type`，而非 `export declare`。不要使用 `declare class` 或 `declare module`。成员块形式的 `declare type` 只描述宿主 Type 形状，其成员签名不参与编译器推断；参数列表形式的 `declare type Name(...) ReturnType;` 声明方法类型，参与编译期强类型检查。

```aurorascript
@global();

declare const APP_NAME;
declare func HOST_ADD(left, right);

declare type Stats {
    static func mean(Number a, Number b) Number;
}

declare type Vec2 {
    constructor(Number x, Number y);
    Number x;
    func length() Number;
}

declare type Action(Number value) void;
```

声明文件仅为编译时元数据；不会创建或初始化宿主值。宿主仍须在 script domain 上定义名称：

```csharp
using var domain = engine.CreateDomain(global =>
{
    global.Define("APP_NAME", "Aurora");
    global.Define("HOST_ADD", (Func<int, int, int>)((left, right) => left + right));
});
```

全局声明文件规则：

- `@global();` 必须是第一个有效语句。
- 不能同时包含 `@module`、`import`、`include` 或 `export`。
- `declare var/const` 接受一个简单名称，无初始化器或解构。
- `declare func` 描述宿主回调并以 `;` 结尾。
- `declare type Name { ... }` 描述 `[NativeType]`：仅静态成员且无 `constructor` 的 Type 不可 `new`。
- `declare type Name(...) ReturnType;` 声明方法类型，对项目内所有模块可见，可直接作为参数或返回类型使用，详见[类型与强类型](Types-and-Strong-Typing#方法类型type-name)。
- 不要将 `declare` 放在普通模块内。

宿主用户状态通过模块级 [`context`](#执行上下文) 绑定，不再使用 `$state`。可变 arity 使用 rest 参数，而不是 `$args`。

## Module 还是 CompileBlock？

源包含 `@module`、include、模块级声明、导出函数，或需要从源码加载依赖时，使用完整模块：

```aurorascript
@module(MAIN);

export func run(left, right) {
    return left + right;
}
```

宿主只需要带已知参数列表的函数体时使用 `CompileBlock`：

```aurorascript
var total = 0;
var count = values.length;
for (var i = 0; i < count; i++) {
    total += values[i];
}
return total;
```

Compile block 不支持 `@module`、`@global();`、`include`、`export` 或 `declare`。宿主将 `values` 等名称作为参数提供，块通常应以 `return` 结尾。

宿主设置 `CompileBlockOptions.Domain` 后，块可在开头 import 该域已加载的用户模块和已启用扩展包。块保持函数体，不加载依赖源码或初始化模块。native/const 成员可静态绑定，普通可变成员动态调用；块固定绑定该域。示例及依赖变更规则见 [CompiledBlock](API-Host-CompiledBlock)。

## 后续步骤

- [类型与强类型](Types-and-Strong-Typing) · [Native 函数](Native-Functions) — 优化路径与 ABI。
- 各字面量类型的完整语法与成员参考：[String](API-String)、[Number](API-Number)、[Array](API-Array)、[Object](API-Object)、[Regex](API-Regex)。
- [宿主集成](Host-Integration)：配置 resolver、domain、state 和 CLR 互操作。
- [实用手册](Cookbook)：常见任务的完整小示例。
- [性能与基准测试](Performance-and-Benchmarks)：热路径模式与可复现测量。
- [TDoc Typed Document](Typed-Document)：保留日期、packed array、路径和已注册 CLR/CIL 类型的数据格式。
