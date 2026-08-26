# Cookbook

针对常见模块加载、宿主状态、数据与执行工作流，改编以下聚焦示例。

适用于 **4.0.0**。

[首页](Home) · [语言指南](Language-Guide) · [宿主集成](Host-Integration)

<details>
<summary>本页目录</summary>

- [从内存加载模块](#loading-modules-from-memory)
- [传递宿主状态](#passing-host-state)
- [组合模块](#composing-modules)
- [安全处理 JSON](#safely-handling-json)
- [构建长文本](#building-long-text)
- [执行前检查](#pre-execution-checks)
- [后续步骤](#next-steps)

</details>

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

将每次运行的数据放入 `ScriptObject`，并通过 `$state` 读取。不要将按请求的数据写入引擎级全局原型。

```csharp
var state = new ScriptObject();
state.Define("Tenant", "acme");
using var domain = engine.CreateDomain(userState: state);
```

```aurorascript
@module(MAIN);

export func tenantMessage() {
    return "hello " + $state.Tenant;
}
```

## 组合模块

让每个模块导出明确的函数或常量，并按相对路径导入。最终路径解析由 Source Resolver 控制。

```aurorascript
// lib/format.as
@module(FORMAT);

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

## 执行前检查

在生成、热更新或用户编辑的脚本流程中，先进行编译检查，再创建或替换运行中的域。MCP 客户端可使用 `aurora_check_script` 或 `aurora_check_file` 执行相同预检。

```csharp
await engine.BuildAsync("main.as");
using var domain = engine.CreateDomain();
var result = domain.Execute("MAIN", "run");
```

## 后续步骤

- [宿主集成](Host-Integration) 了解生产宿主配置。
- [脚本 API 参考](API-Script-Reference) 了解完整成员语义。
