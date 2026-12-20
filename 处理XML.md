# 读取与构造 XML

[首页](Home) › [进阶指南](进阶指南) › [数据与序列化](数据与序列化)

当接口已经使用元素、命名空间和属性时，通过 XML 文档对象逐层读取或构造数据。

**本页**　[读取同名兄弟节点](#读取同名兄弟节点) · [写入命名空间并读回](#写入命名空间并读回) · [输入边界](#输入边界)

## 读取同名兄弟节点

**代码块**　预期显示 `7`　[运行方法](运行教程示例)

```as
var doc = XML.parse('<s><bin n="2"/><skip/><bin n="5"/></s>');
var node = doc.root.child("bin");
var sum = 0;
while (node != null) {
    if (node.hasAttribute("n")) sum += Number.parseInt(node.getAttribute("n"));
    node = node.next("bin");
}
return sum;
```

`child` 从当前元素向下查找第一个匹配元素，`next` 查找后面的匹配兄弟。中间的 `skip` 不参与计算。属性是文本，转为数量前要验证格式。

## 写入命名空间并读回

**代码块**　预期显示 `A&B`　[运行方法](运行教程示例)

```as
var doc = XML.create("orders", "urn:orders");
var one = doc.root.appendElement("order", "urn:orders");
one.setAttribute("id", "O7");
one.setText("A&B");
var text = XML.stringify(doc);
var copy = XML.parse(text);
return copy.root.child("order", "urn:orders").text;
```

用元素方法处理文本，避免自己拼接包含 `&`、尖括号或引号的 XML。查询存在命名空间的元素时，把本地名和命名空间 URI 分开传入。

## 输入边界

当前读取器禁用 DTD，外部解析器设为空。宿主可通过 `RuntimeOptionsBuilder.XmlLimits` 控制字符数、深度、节点数和单元素属性数。对接入报文保留超限测试，不要为了通过一份大文件移除所有限制。

---

**相关内容**　[XML 文档与元素](脚本文档树) · [XML 限额和文档对象](宿主XML文档) · [检查脚本到底能访问什么](能力与权限边界)

上一篇 [用 JSON 交换普通数据](处理JSON)　·　[章节目录](数据与序列化)　·　下一篇 [选择 TDoc 类型化文档](认识TDoc)
