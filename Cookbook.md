# 实用手册

可直接复制的示例：模块加载、宿主状态、数据处理和执行工作流。

适用于 **4.0.0**。

[首页](Home) · [语言指南](Language-Guide) · [宿主集成](Host-Integration)

## 从内存加载模块

适用于测试、规则编辑器，或脚本不应写入磁盘的场景。

```csharp
var resolver = ScriptSources.Memory("mem://rules/")
    .Add("main.as", """
        @module(RULES);
        export func score(value) { return value * 2; }
        """);

var options = EngineOptions.Default.WithCompiler(c =>
{
    c.SourceResolver = resolver;
    c.Mode = CompilationMode.Dynamic;
});

var engine = new AuroraEngine(options);
await engine.BuildAsync("main.as");
using var domain = engine.CreateDomain();
var score = domain.Execute("RULES", "score", ScriptDatum.FromNumber(21));
```

## 传递宿主状态

将每次运行的数据放入 `ScriptObject`（需要原生字段时使用 public `[AuroraNativeType]`），并通过模块级 `context` 读取。不要将按请求的数据写入引擎级全局原型。

```csharp
using var domain = engine.CreateDomain(userState: new UserState());
```

```aurorascript
@module(MAIN);
context user as UserState;

export func tenantMessage() {
    return "hello " + user.name;
}
```

## 组合模块

让每个模块导出明确的函数或常量，并通过相对路径导入。最终路径解析由 Source Resolver 控制。

```aurorascript
// lib/format.as
export func label(name) {
    return "[" + name.trim() + "]";
}
```

```aurorascript
// main.as
@module(MAIN);
import format from "./lib/format";

export func run(name) {
    return format.label(name);
}
```

`lib/format.as` 有意保持匿名。`main.as` 通过解析后的路径导入它，而只有宿主调用的入口需要 `@module(MAIN);`。

## 安全处理 JSON

仅对可信、格式良好的文本调用 `JSON.parse`。对于无效输入，在宿主边界返回错误，或捕获并转换为项目约定的错误结果。

```aurorascript
func readEnabled(text) {
    var config = JSON.parse(text);
    return Boolean(config.enabled);
}

return readEnabled('{"enabled":true}');
```

## 构建长文本

在循环中使用 `StringBuffer`，最后一次性读取文本。

```aurorascript
var buffer = new StringBuffer();
for (var i = 0; i < 3; i++) {
    buffer.appendLine("item=" + i);
}
return buffer.toString();
```

`typeof buffer` 为 `"StringBuffer"`，而非 `"object"` 或 `"string"`。

## 执行前检查

在生成、热补丁或用户编辑的脚本流程中，先进行编译检查，再创建或替换运行中的 domain。MCP 客户端可使用 `aurora_check_script` 或 `aurora_check_file` 进行同样的预检。

```csharp
await engine.BuildAsync("main.as");
using var domain = engine.CreateDomain();
var result = domain.Execute("MAIN", "run");
```

## 后续步骤

- [宿主集成](Host-Integration) — 生产环境宿主配置。
- [脚本 API 参考](API-Script-Reference) — 完整成员语义。
