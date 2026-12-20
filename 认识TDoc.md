# 选择 TDoc 类型化文档

[首页](Home) › [进阶指南](进阶指南) › [数据与序列化](数据与序列化)

TDoc 可以在数据中保留显式类型和只读标记。脚本与宿主共享相同的数据表达。

**本页**　[三个入口](#三个入口) · [从文本到精确类型](#从文本到精确类型) · [格式选择](#格式选择)

## 三个入口

| 入口 | 输入 | 使用时机 |
|---|---|---|
| `tdoc` 字面量 | 脚本中的数据结构和表达式 | 代码需要组合当前值 |
| `TDoc.parse`、`TDoc.stringify` | 独立文本与脚本值 | 脚本内读写配置 |
| `TypedDocumentSerializer`、`AuroraTypedDocument` | 宿主中的文本、文件或流 | 部署配置、保存数据、验证格式 |

## 从文本到精确类型

**代码块**　预期显示 `R2-9`　[运行方法](运行教程示例)

```as
var doc = TDoc.parse('Object { readonly route "R2", Int32Array stops [4, 9] }');
var saved = TDoc.stringify(doc);
var restored = TDoc.parse(saved);
return restored.route + "-" + restored.stops[1];
```

这段配置里，`route` 有只读标记，`stops` 是固定元素类型的数组。读取后依然按各自规则访问。核对往返结果时，应检查字段值、类型和可写性，避免依赖缩进与空格。

## 格式选择

- 对接外部已有 JSON 协议，先选[用 JSON 交换普通数据](处理JSON)。
- 需要命名空间与 XML 元素结构，先选[读取与构造 XML](处理XML)。
- 脚本和 C# 共同使用的配置需要类型信息或自定义标量时，优先评估 TDoc。

一个宿主类标注 `[NativeType]` 后，还要实现 `INativeTypedDocument` 才能按原生文档契约参与读写。

---

**相关内容**　[TDoc 对象、数组与标量](TDoc语法) · [在 TDoc 字面量中插入脚本值](TDoc脚本字面量) · [普通 C# 类的 TDoc 读写契约](原生类型序列化)

上一篇 [读取与构造 XML](处理XML)　·　[章节目录](数据与序列化)　·　下一篇 [TDoc 对象、数组与标量](TDoc语法)
