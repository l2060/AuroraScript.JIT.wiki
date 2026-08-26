# AuroraScript 语言指南

学习 AuroraScript 的核心语法、模块模型、运行时值和宿主全局声明。

适用于 **4.0.0**。

[首页](Home) · [脚本 API 参考](API-Script-Reference)

这是一份完整的编写教程。AuroraScript 受 JavaScript 启发，并非 ECMAScript 实现；请使用本指南和 [脚本 API 参考](API-Script-Reference)，而非假设浏览器或 Node.js API。

## 本页目录

- [源文件基础](#源文件基础)
- [模块与依赖](#模块与依赖)
- [变量、常量与作用域](#变量常量与作用域)
- [函数、方法与闭包](#函数方法与闭包)
- [字面量与类型构造](#字面量与类型构造)
- [类型模型与强类型](#类型模型与强类型)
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

`export` 仅在模块作用域使用。支持的导出声明为 `func`/`function`、`var`、`const` 和 `enum`；无 `export` 的辅助声明对模块私有。`export declare` 无效——宿主声明属于 `@global();` 文件。

保持模块初始化轻量。顶层初始化器在模块加载时运行，导出函数在调用时运行。优先提供小型导出 API 和私有辅助函数，而非导出每个中间值。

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

使用 `func` 或 `function` 声明命名函数。没有返回类型注解；返回值决定运行时结果。

```aurorascript
func clamp(value, minimum, maximum) {
    if (value < minimum) return minimum;
    if (value > maximum) return maximum;
    return value;
}

function label(value = "unknown") {
    return `value=${value}`;
}

return label(clamp(42, 0, 10)); // "value=10"
```

参数可有默认表达式。rest 参数以 `...` 开头，必须为最后一个，并收集剩余参数：

```aurorascript
func sum(first, ...rest) {
    var total = first;
    for (var value in rest) total += value;
    return total;
}

func describe(value) {
    return [$args.length, value];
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

## 字面量与类型构造

核心值类型使用直接字面量。其他运行时类型用其文档化的构造函数或工厂创建。

| 值 | 脚本形式 | 详情 |
| --- | --- | --- |
| String | `'text'`, `"text"`, template string, or a block string starting with <code>|&gt; </code> | [String syntax](API-String#script-syntax) |
| Number | `42`, `3.14`, `6e2`, `0xFFF`, `100_00` | [Number syntax](API-Number#script-syntax) |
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

数值字面量为十进制整数或分数、指数形式如 `6.02e23`、十六进制如 `0xFFF`，或带分隔符的十进制如 `100_00`。分隔符必须在十进制数字之间；不支持二进制、八进制和 BigInt 字面量形式。脚本数字为双精度，安全整数范围外的整数可能丢失精度。见 [Number syntax](API-Number#script-syntax)。

对没有通用脚本字面量的类型使用 `new`。常见示例：`new Date(value)`、`new Path(root, ...segments)`、`new HashMap(capacity)`、`new StringBuffer(initialValue)`、`new Error(message)`，以及固定长度 packed array 如 `new Int32Array(length)` 或 `new Float64Array(length)`。对通用数组，`new Array(length)` 创建 `length` 个实际 `null` 槽；仅需预留存储时使用 `Array.withCapacity(length)`。[Script API Reference](API-Script-Reference) 列出可用构造函数；[TDoc](API-TDoc#native-tdoc-literals) 也为 typed document 值提供 `tdoc` 字面量形式。

## 类型模型与强类型

AuroraScript 在源级别可动态使用：变量声明不含 `int`、`string` 或 `bool` 注解，值可跨越动态对象或宿主边界。每个值仍有运行时 kind，编译器执行流分析，在能证明保留脚本语义时将稳定 kind 保持为原生表示。

核心运行时 kind：

| 种类 | 典型值 | 用途 |
| --- | --- | --- |
| `number` | `42`, `3.14`, `Number.NaN` | 双精度脚本数字。 |
| `string` | `'text'`, `"text"`, templates | 不可变 UTF-16 文本。 |
| `boolean` | `true`, `false` | 真值。 |
| `null` | `null` | 缺失值。 |
| `object` | `{ ... }`, `Date`, `Path`, `HashMap` | 带属性或类型特定成员的对象。 |
| `array` | `[1, 2]` | 可增长异构集合。 |
| `function` | `func`, arrow lambdas | 可调用值与闭包。 |
| `enum` | `enum Status { Ready, Failed = 4 }` | 成员为数值的只读对象。 |
| object-like built-ins | `Error`, `Regex`, `Date`, `Path`, `HashMap`, `StringBuffer`, `Proxy` | 类型特定的对象值。 |
| packed arrays | `Int8Array`, `UInt8Array`, `Int16Array`, `UInt16Array`, `Int32Array`, `UInt32Array`, `Int64Array`, `UInt64Array`, `Float64Array`, `BooleanArray` | 固定长度同构存储。 |

没有单独的 `Unit` 或 `void` 值类型。裸 `return;` 产生运行时缺失值（`null`），而非 distinct unit 对象。当前运行时暴露 `Float64Array` 用于浮点 packed 存储；`Float32Array` 及其他 `Float*` 构造函数不可用。

使用 `typeof` 进行运行时类型名检查。原始和特权 kind 保持小写；共享 object 存储的原生对象报告其构造函数名：

```aurorascript
return [
    typeof 1,                      // "number"
    typeof "text",                 // "string"
    typeof true,                   // "boolean"
    typeof null,                   // "null"
    typeof [],                     // "array"
    typeof {},                     // "object"
    typeof new Int8Array(2),       // "Int8Array"
    typeof new StringBuffer(""),   // "StringBuffer"
    typeof new HashMap(),          // "HashMap"
    typeof new Path("mem://app"),  // "Path"
];
```

`typeof` 不是静态声明，也不是 JavaScript `typeof`（packed array 不是 `"object"`）。宿主代码应调用 `ScriptDatum.TypeOf` / `GetTypeName` 获取相同字符串；`ValueKind` 仅是 datum 存储标签。`check Int8Array bytes` 等精确断言仍可用于 typed 后端。需要谓词而非名称时，`Array.isArray(value)`、`Path.isPath(value)`、`Number.isInteger(value)` 和 `Number.isNaN(value)` 等辅助 API 仍然有用。

### Packed array 构造函数

Packed array 固定长度且零初始化。其元素存储和常见用途：

| 构造函数 | 原生存储 | 典型用途 |
| --- | --- | --- |
| `Int8Array` | signed 8-bit integer | 紧凑有符号字节与标志 |
| `UInt8Array` | unsigned 8-bit integer | 原始字节与协议缓冲区 |
| `Int16Array` | signed 16-bit integer | 采样与坐标增量 |
| `UInt16Array` | unsigned 16-bit integer | 字符码与小计数器 |
| `Int32Array` | signed 32-bit integer | 索引、计数器与位运算内核 |
| `UInt32Array` | unsigned 32-bit integer | 掩码、哈希与打包颜色 |
| `Int64Array` | signed 64-bit integer | ticks 与宽偏移 |
| `UInt64Array` | unsigned 64-bit integer | 宽哈希与序列号 |
| `Float64Array` | 64-bit floating point | 分数、`NaN` 与无穷 |
| `BooleanArray` | Boolean | 访问集合与特性标志 |

用 `new TypeName(length)` 构造，赋值数值索引，支持时使用 `fill`。Packed array 不提供 `push`、`pop` 或元素删除。当前没有 `Float32Array`。

### 此处「强类型」的含义

编译器的 typed 流路径是优化与正确性边界，而非第二种源语言语法。例如，稳定的整数循环可保持原生 CIL `int`，普通数值算术可保持原生 `double`，Boolean 条件可保持原生 `bool`，直到必须暴露动态值：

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

编译器无法证明单一种类时——值存入通用对象、通过动态属性读取、传给未知宿主回调，或以无关 kind 重新赋值——会回退到普通 `ScriptDatum` 路径。回退是有意的，保留动态语言行为。

Packed array 使元素类型显式：

```aurorascript
var distances = new Int32Array(nodeCount);
var scores = new Float64Array(nodeCount);
var visited = new BooleanArray(nodeCount);

for (var i = 0; i < nodeCount; i++) {
    distances[i] = i;
    scores[i] = i * 0.5;
    visited[i] = false;
}
```

它们提供固定长度、连续原始存储、可预测的元素转换/范围规则，以及比通用 `Array` 更少的每元素分配。将精确的 packed array 值保存在局部变量或直接传给特化辅助函数；放入普通对象会擦除编译时元素类型，读回时使用动态访问路径。

`UInt8Array`、`Int16Array`、`Int32Array`、`Int64Array` 及其他 packed array 同样符合快速路径；仅元素宽度不会禁用特化。动态容器、未知回调或被扩展为通用 `object`/`ScriptDatum` 的值才会强制回退。因转换和边界检查可能在消除装箱后成为剩余成本，请针对各工作负载测量。

对于稳定的同模块辅助调用，编译器可推断直接原生调用图。当辅助函数必须在保守分析下保持直接可调用时，`@directCall` 是可选提示：

```aurorascript
@directCall
func addOne(value) {
    return value + 1;
}
```

这不是用户可见的类型注解。它请求编译器特化已证明的调用图，同时在不受支持的边界保留普通动态回退。权衡见 [Performance and Benchmarks](Performance-and-Benchmarks)。

### 原生路径为何重要

- 通用 `Array` 存储动态 `ScriptDatum` 槽；稳定原生局部变量避免重复装箱和临时包装值。
- 已证明的数值运算、索引和同模块调用可使用直接 CIL 指令，而非通用属性查找和 `ValueOps` 分派。
- Packed array 以实际宽度存储元素，改善大型同构数据集的内存使用和缓存局部性。

### 为何使用显式类型

- 内存布局、固定长度或数值吞吐量重要时选择 packed array。
- 字节数据用 `Int8Array`/`UInt8Array`，索引和位运算内核用 `Int32Array`，分数和非有限数用 `Float64Array`，标志用 `BooleanArray`。
- 值必须在序列化中保留标识时使用 TDoc 显式类型名。例如 `tdoc Int64Array [...]` 保留普通数值数组无法精确表达的 64 位存储。
- 已注册 CLR/CIL 类型仅在宿主有意暴露时使用；脚本类型名不会加载任意 .NET 类型。

因此强类型在不强制每个脚本放弃动态值的前提下，增加可预测存储、更安全的边界，以及无分配原生循环的路径。

## 对象、数组与内置值

普通对象适合灵活属性，`Array` 适合异构集合。对已知长度的数值循环，优先 `Int32Array`、`Float64Array`、`Int8Array` 或 `BooleanArray`。详细成员按对象在 [Script API Reference](API-Script-Reference) 中查找。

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

通过 `ScriptGlobal` 注入的名称可在脚本中直接使用。为编辑器诊断和补全，添加 Resolver 可见的独立 `@global();` 声明文件；使用 `declare const`、`declare var` 或 `declare func`，而非 `export declare`。

```aurorascript
@global();

declare const APP_NAME;
declare func HOST_ADD(left, right);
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
- 不要将 `declare` 放在普通模块内。

脚本直接读取编译器提供的 [$state 和 $args](API-Special-Values)。`$state` 是宿主提供的用户状态，`$args` 包含当前函数收到的参数。

## Module 还是 CompileBlock？

源包含 `@module`、import/include、模块级声明、导出函数，或宿主将构建一次并重复调用时，使用完整模块：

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

Compile block 不支持 `@module`、`@global();`、`import`、`include`、`export` 或 `declare`。宿主将 `values` 等名称作为参数提供，块通常应以 `return` 结尾。

## 后续步骤

- 各字面量类型的完整语法与成员参考：[String](API-String)、[Number](API-Number)、[Array](API-Array)、[Object](API-Object)、[Regex](API-Regex)。
- [宿主集成](Host-Integration)：配置 resolver、domain、state 和 CLR 互操作。
- [实用手册](Cookbook)：常见任务的完整小示例。
- [性能与基准测试](Performance-and-Benchmarks)：热路径模式与可复现测量。
- [TDoc Typed Document](Typed-Document)：保留日期、packed array、路径和已注册 CLR/CIL 类型的数据格式。
