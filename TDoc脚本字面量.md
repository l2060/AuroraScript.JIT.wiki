# 在 TDoc 字面量中使用表达式

[首页](Home) › [进阶指南](进阶指南) › [数据与序列化](数据与序列化)

在脚本的 `tdoc` 字面量中，字段值和数组元素都可以直接写变量、属性访问、函数调用或算术表达式。字段的写法是 `[readonly] [类型] 字段名 值`。字段名和值之间用空白分隔，成员之间用逗号分隔。

**本页**　[直接使用变量和表达式](#直接使用变量和表达式) · [区分字段名和类型名](#区分字段名和类型名) · [修改字段和保存结果](#修改字段和保存结果)

## 直接使用变量和表达式

**代码块**　预期显示 `B-12`　[运行方法](运行教程示例)

```as
var zone = "B";
var count = 6;
var row = tdoc Object {
    readonly id zone,
    slots [count, count * 2]
};
count = 10;
return row.id + "-" + row.slots[1];
```

`readonly id zone` 把变量 `zone` 的值写入只读字段 `id`。创建 `row` 时，脚本按书写顺序对每个值求值一次，`slots` 得到 `[6, 12]`。随后修改 `count`，已经算出的数组元素保持原值。

字段名和类型名在源码中确定。要计算整个文档的根值，可以写 `tdoc (count * 2)`。

## 区分字段名和类型名

当两个未加引号的标识符后面紧跟中括号、减号或单参数括号时，解析器会把第一个标识符当作类型名。例如，`Player array[0]` 会把 `Player` 当作类型名。要把 `array[0]` 写入字段 `Player`，可以显式声明类型，也可以给字段名加引号。

| 值的来源 | 显式声明字段类型 | 省略类型并给字段名加引号 |
| --- | --- | --- |
| 数组下标 | `int32 Player array[0]` | `"Player" array[0]` |
| 减法 | `Number left count - 1` | `"left" count - 1` |
| 单参数调用 | `Number total twice(count)` | `"total" twice(count)` |

增加空格或把值写成 `Player (array[0])` 都不能消除歧义。普通属性访问可以直接写成 `name user.name`。

**模块示例**　预期显示 `128`　[运行方法](运行教程示例)

```as
@module(GUIDE);

export func run() {
    var array = [127];
    var row = tdoc {
        int32 Player array[0],
        "next" array[0] + 1
    };
    row.Player = row.next;
    return row.Player;
}
```

创建对象时写 `int32 Player array[0]`，后续赋值写 `row.Player = row.next`。`int32` 约束初始值和后续写入。这里赋入 `128` 合法，赋入 `1.5` 会触发类型检查。未声明类型的 `next` 字段可以改存其他类型的值。

## 修改字段和保存结果

**代码块**　预期显示 `B-5`　[运行方法](运行教程示例)

```as
var zone = "B";
var row = tdoc { readonly id zone, weight 4 };
row.weight = row.weight + 1;
var restored = TDoc.parse(TDoc.stringify(row));
try { restored.id = "C"; } catch {
    return restored.id + "-" + restored.weight;
}
return "出现非预期的写入";
```

`TDoc.stringify` 保存求值后的数据和只读标记。`readonly` 限制当前字段的写入，不会递归冻结它引用的对象。

独立的 `.tdoc` 文件和 `TDoc.parse(text)` 只接受数据。上例保存的文本是 `{readonly id "B",weight 5}`。读取时不会访问脚本变量 `zone`，也不会执行表达式。

---

**相关内容**　[TDoc 对象、数组与标量](TDoc语法) · [保存动态字段和只读标记](持久化动态属性) · [案例五　读取、校验并保存关卡配置](类型化关卡配置)

上一篇 [TDoc 对象、数组与标量](TDoc语法)　·　[章节目录](数据与序列化)　·　下一篇 [普通 C# 类的 TDoc 读写契约](原生类型序列化)
