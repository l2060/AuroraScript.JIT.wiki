# ScriptJsonSerializer 序列化接口

[首页](Home) › [API 查询](API查询) › [C# 宿主 API 查询](宿主API查询)

从 C# 读取 JSON，检查脚本对象并按指定的缩进格式写回文本。

**本页**　[写入后再读回](#写入后再读回) · [替换实现前](#替换实现前) · [ScriptJsonSerializer](#scriptjsonserializer) · [StandardScriptJsonSerializer](#standardscriptjsonserializer) · [DebuggerScriptSerializer](#debuggerscriptserializer)

**命名空间**　`AuroraScript.Runtime.Serialization`

**涉及类型**　`ScriptJsonSerializer` · `StandardScriptJsonSerializer` · `DebuggerScriptSerializer`

## 写入后再读回

**`Program.cs`**

```csharp
using AuroraScript.Runtime;
using AuroraScript.Runtime.Serialization;
using AuroraScript.Runtime.Types;

var row = new ScriptObject();
row.Define("size", ScriptDatum.FromNumber(20));
var json = ScriptJsonSerializer.Default;
var text = json.Serialize(ScriptDatum.FromObject(row), indented: true);
var copy = json.Deserialize(text);
Console.WriteLine(copy.GetPropertyValue("size"));
```

**控制台输出**

```text
20
```

`Default` 使用 `StandardScriptJsonSerializer`。`DebuggerScriptSerializer` 面向调试信息，不宜直接作为外部业务协议。注意 `Serialize` 接收 `ScriptDatum`，`Deserialize` 返回 `ScriptObject`。从脚本一侧调用时查看[JSON 文本与脚本值](脚本数据交换)。

## 替换实现前

准备一组包含空值、嵌套数组、大整数和普通对象的输入。把新实现配置在 `RuntimeOptionsBuilder.JsonSerializer`，从 C# 和脚本两个入口分别验证。若协议要求精确保留类型信息，再评估[TDoc](宿主类型化文档)。

## ScriptJsonSerializer

```csharp
static readonly ScriptJsonSerializer Default
string Serialize(ScriptDatum datum, EngineOptions options = null, bool indented = false)
ScriptObject Deserialize(string jsonText, EngineOptions options = null)
ScriptJsonSerializer()
```

## StandardScriptJsonSerializer

```csharp
StandardScriptJsonSerializer()
```

## DebuggerScriptSerializer

```csharp
DebuggerScriptSerializer()
```

---

**相关内容**　[JSON 文本与脚本值](脚本数据交换) · [用 JSON 交换普通数据](处理JSON) · [RuntimeOptions 运行配置](宿主运行配置)

上一篇 [ScriptProxy、ScriptType 与 ScriptError](宿主代理与错误)　·　[章节目录](宿主API查询)　·　下一篇 [XML 限额和文档对象](宿主XML文档)
