# XML 限额和文档对象

[首页](Home) › [API 查询](API查询) › [C# 宿主 API 查询](宿主API查询)

设置 XML 输入输出、树深度和节点数量上限，读取文档与元素的宿主表示。

**本页**　[用配置收紧深度](#用配置收紧深度) · [默认限额](#默认限额) · [XmlDocumentLimits](#xmldocumentlimits) · [ScriptXmlDocument](#scriptxmldocument) · [ScriptXmlElement](#scriptxmlelement)

**命名空间**　`AuroraScript.Runtime.Builtin`

**涉及类型**　`XmlDocumentLimits` · `ScriptXmlDocument` · `ScriptXmlElement`

## 用配置收紧深度

**`Program.cs`**

```csharp
using AuroraScript;
using AuroraScript.Runtime.Builtin;

var settings = EngineOptions.Default.WithRuntime(r =>
    r.XmlLimits = XmlDocumentLimits.Default with { MaxDepth = 24 });
Console.WriteLine(settings.Runtime.XmlLimits.MaxDepth);
```

**控制台输出**

```text
24
```

## 默认限额

| 配置 | 默认值 | 单位 |
|---|---:|---|
| `MaxInputCharacters` | 4,194,304 | 输入字符 |
| `MaxOutputCharacters` | 8,388,608 | 输出字符 |
| `MaxDepth` | 128 | 层 |
| `MaxNodes` | 100,000 | 节点 |
| `MaxAttributesPerElement` | 256 | 每个元素的属性数 |

字符数和 UTF-8 字节数不同。按业务数据分布选择限额，并检查深层嵌套、超长文本和大量属性的输入。

`ScriptXmlDocument.GetRoot` 取得根元素。`Child` 与 `Next` 查找节点，`SetText` 和 `AppendText` 分别替换与追加。脚本中用 `doc.root` 读取，具体用法见[XML 文档与元素](脚本文档树)。

## XmlDocumentLimits

```csharp
static XmlDocumentLimits Default
int MaxInputCharacters
int MaxOutputCharacters
int MaxDepth
int MaxNodes
int MaxAttributesPerElement
```

```csharp
XmlDocumentLimits()
```

## ScriptXmlDocument

```csharp
ScriptXmlElement GetRoot()
```

## ScriptXmlElement

```csharp
string GetLocalName()
string GetNamespaceUri()
string GetText()
ScriptXmlElement Child(string localName = "", string namespaceUri = "")
ScriptXmlElement Next(string localName = "", string namespaceUri = "")
bool HasAttribute(string localName, string namespaceUri = "")
```

```csharp
string GetAttribute(string localName, string namespaceUri = "")
void SetAttribute(string localName, string value, string namespaceUri = "")
void RemoveAttribute(string localName, string namespaceUri = "")
ScriptXmlElement AppendElement(string localName, string namespaceUri = "")
void AppendText(string value)
void SetText(string value)
```

```csharp
void Remove()
```

---

**相关内容**　[XML 文档与元素](脚本文档树) · [读取与构造 XML](处理XML) · [RuntimeOptions 运行配置](宿主运行配置)

上一篇 [ScriptJsonSerializer 序列化接口](宿主JSON读写)　·　[章节目录](宿主API查询)　·　下一篇 [AuroraTypedDocument 文档读写](宿主类型化文档)
