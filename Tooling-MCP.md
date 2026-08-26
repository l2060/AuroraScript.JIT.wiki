# MCP 服务器

通过 MCP 将 AI 客户端连接到 AuroraScript 文档、验证、执行与诊断。

适用于 **4.0.0**。

[首页](Home) · [工具链](Tooling)

<details>
<summary>本页目录</summary>

- [安装与配置](#installation-and-configuration)
- [推荐工作流](#recommended-workflow)
- [资源](#resources)
- [工具参考](#tool-reference)
- [文件系统覆盖规则](#file-system-overlay-rules)
- [后续步骤](#next-steps)

</details>

## 安装与配置

安装全局 .NET 工具：

```bash
dotnet tool install --global AuroraScript.Mcp --version 4.0.0
```

在 Codex 中添加 MCP 服务器：

```bash
codex mcp add aurora-script -- aurora-mcp
```

也可在 Codex 配置中写入以下内容。Windows 常见路径为 `%USERPROFILE%\.codex\config.toml`；macOS/Linux 常见路径为 `~/.codex/config.toml`。

```toml
[mcp_servers.aurora-script]
type = "stdio"
command = "aurora-mcp"
startup_timeout_sec = 10
tool_timeout_sec = 60
enabled = true
```

本地发布的可执行文件应使用绝对路径并显式设置 `cwd`。

```toml
[mcp_servers.aurora-script]
type = "stdio"
command = "D:\\mcp\\AuroraScript.Mcp.exe"
cwd = "D:\\mcp"
enabled = true
```

## 推荐工作流

1. 先阅读 `aurora://docs/script-best-practices` 与 `aurora://schema/runtime-api`。
2. 使用 `aurora_search_runtime_api` 或 `aurora_get_runtime_api`，而非猜测 API 名称。
3. 使用 `aurora_check_script` 或 `aurora_check_file` 检查生成的代码。
4. 仅在需要结果、stdout 或 stderr 时使用运行工具。
5. 使用 `aurora_validate_best_practices` 查找 AI 编写脚本中的常见不良模式。

## 资源

服务器嵌入以下稳定 URI：

- `aurora://docs/ai`
- `aurora://docs/script-best-practices`
- `aurora://docs/language`
- `aurora://docs/performance`
- `aurora://docs/host-integration`
- `aurora://schema/ebnf`
- `aurora://schema/features`
- `aurora://schema/runtime-api`
- `aurora://schema/host-api`
- `aurora://examples/manifest`

通过 MCP `resources/list` 发现资源，通过 `resources/read` 读取内容。

## 工具参考

参数名称与描述以英文显示。

### `aurora_get_document`

按 id 或资源相对路径读取语言材料。

**参数：**

- `id`  
  必填。文档 id 或资源相对路径；先用 `aurora_list_documents` 发现。

**返回值**

文档文本与 MIME 类型。

```json
{ "name": "aurora_get_document", "arguments": { "id": "script-best-practices" } }
```

### `aurora_list_documents`

列出嵌入的文档、schema 与示例。

**参数：**

- `prefix`  
  可选。按相对路径前缀过滤，如 `docs/`、`schema/` 或 `examples/`。

**返回值**

包含 id、URI、路径、名称、描述与 MIME 类型的列表。

```json
{ "name": "aurora_list_documents", "arguments": { "prefix": "schema/" } }
```

### `aurora_list_features`

返回结构化语言特性元数据。

**参数：**

- 无。

**返回值**

`features` schema 的 JSON 文本。

```json
{ "name": "aurora_list_features", "arguments": {} }
```

### `aurora_check_script`

对内存中的源码进行编译检查（完整模块或 `CompileBlock` 主体），不执行。

**参数：**

- `source`  
  必填。待检查的 AuroraScript 源码。
- `mode`  
  可选。`module` 或 `block`；默认为 module 模式。
- `sourceName`  
  可选。诊断中显示的虚拟文件名。
- `parameters`  
  可选。`block` 模式的位置参数名。
- `sources`  
  可选。用于 `import` / `include` 的内存依赖源码，按路径键控。

**返回值**

编译成功与否及诊断集合。

```json
{
  "name": "aurora_check_script",
  "arguments": {
    "source": "@module(TEST); export func run() { return 42; }",
    "sourceName": "main.as"
  }
}
```

### `aurora_run_script`

编译并运行内存中的源码，适用于单个模块、模块依赖或 `CompileBlock`。

**参数：**

- `source`  
  必填。待编译源码。
- `mode`  
  可选。`module` 或 `block`。
- `sourceName`  
  可选。虚拟文件名。
- `moduleName`  
  module 模式下可选。要执行的模块名；默认为 `TEST`。
- `methodName`  
  module 模式下可选。要调用的导出函数；默认为 `run`。
- `parameters`  
  block 模式下可选。`CompileBlock` 参数名。
- `arguments`  
  可选。转换为 AuroraScript 参数的 JSON 值数组。
- `sources`  
  可选。按路径键控的内存依赖源码。

**返回值**

结果、stdout、stderr、诊断与运行时错误。

```json
{
  "name": "aurora_run_script",
  "arguments": {
    "mode": "block",
    "source": "return left + right;",
    "parameters": ["left", "right"],
    "arguments": [20, 22]
  }
}
```

### `aurora_check_file`

检查文件系统入口脚本及其依赖图，不执行。

**参数：**

- `rootDirectory`  
  必填。文件系统 Resolver 根目录。
- `entryPath`  
  必填。相对于 `rootDirectory` 的入口 `.as` 路径，或根目录下的绝对路径。
- `extName`  
  可选。脚本扩展名；默认为 `.as`。
- `sources`  
  可选。按根相对路径键控的内存覆盖；使用 `/`，且仅当解析目标仍在根目录下时覆盖才生效。

**返回值**

编译结果与诊断。

```json
{ "name": "aurora_check_file", "arguments": { "rootDirectory": "scripts", "entryPath": "main.as" } }
```

### `aurora_run_file`

编译并运行文件系统入口脚本及其依赖图。

**参数：**

- `rootDirectory`  
  必填。文件系统 Resolver 根目录。
- `entryPath`  
  必填。入口脚本路径。
- `moduleName`  
  必填。要执行的导出模块名。
- `methodName`  
  可选。导出函数名；默认为 `run`。
- `arguments`  
  可选。JSON 参数数组。
- `extName`  
  可选。脚本扩展名；默认为 `.as`。
- `sources`  
  可选。内存覆盖源码。

**返回值**

结果、输出、诊断与运行时错误。

```json
{
  "name": "aurora_run_file",
  "arguments": { "rootDirectory": "examples/tests", "entryPath": "main.as", "moduleName": "MAIN", "methodName": "run" }
}
```

### `aurora_build_workspace`

编译文件系统根目录下 Resolver 可见的所有脚本。

**参数：**

- `rootDirectory`  
  必填。文件系统 Resolver 根目录。
- `extName`  
  可选。脚本扩展名；默认为 `.as`。
- `sources`  
  可选。内存覆盖源码。

**返回值**

工作区编译结果与诊断。

```json
{ "name": "aurora_build_workspace", "arguments": { "rootDirectory": "scripts" } }
```

### `aurora_search_runtime_api`

搜索结构化脚本运行时 API 索引。

**参数：**

- `query`  
  必填。名称或文本，如 `String.trim`、`HashMap` 或 `appendLine`。
- `limit`  
  可选。最大结果数；默认为 `20`。

**返回值**

匹配的运行时 API 条目。

```json
{ "name": "aurora_search_runtime_api", "arguments": { "query": "StringBuffer", "limit": 10 } }
```

### `aurora_get_runtime_api`

按 API 路径读取一条结构化运行时条目。

**参数：**

- `path`  
  必填。运行时 API 路径，如 `Math`、`Array.push`、`String.trim` 或 `HashMap.get`。

**返回值**

包含签名、参数与文档的 API 条目。

```json
{ "name": "aurora_get_runtime_api", "arguments": { "path": "Array.push" } }
```

### `aurora_list_examples`

从语言包 manifest 列出有效、无效或全部示例。

**参数：**

- `kind`  
  可选。`valid`、`invalid` 或 `all`。

**返回值**

示例 manifest 条目。

```json
{ "name": "aurora_list_examples", "arguments": { "kind": "valid" } }
```

### `aurora_get_example`

按 manifest 路径读取嵌入示例。

**参数：**

- `path`  
  必填。示例路径，如 `valid/templates.as` 或 `invalid/const-assignment.as`。

**返回值**

示例源码文本与 MIME 类型。

```json
{ "name": "aurora_get_example", "arguments": { "path": "valid/templates.as" } }
```

### `aurora_validate_best_practices`

检查 AI 编写的源码中的已知编写模式问题。

**参数：**

- `source`  
  必填。待检查源码。
- `mode`  
  可选。`module` 或 `block`。

**返回值**

最佳实践警告集合。

```json
{
  "name": "aurora_validate_best_practices",
  "arguments": { "mode": "block", "source": "for (var i = 0; i < items.length; i++) { total += items[i]; } return total;" }
}
```

### `aurora_explain_diagnostic`

解释常见 AuroraScript 编译器诊断及可能的修复。

**参数：**

- `message`  
  必填。编译器诊断消息。

**返回值**

诊断含义与建议修复。

```json
{ "name": "aurora_explain_diagnostic", "arguments": { "message": "Cannot assign to const value." } }
```

## 文件系统覆盖规则

`aurora_check_file`、`aurora_run_file` 与 `aurora_build_workspace` 将可选的内存 `sources` 置于磁盘 Resolver 之前。键使用 `/` 规范化并相对于 `rootDirectory` 解析；先匹配的 Resolver 优先，但覆盖仅在解析目标仍在内存根目录下时命中。不同协议或不重叠的根目录无法相互覆盖。

## 后续步骤

- [工具链](Tooling) 对比可用集成。
- [故障排查与安全](Troubleshooting-and-Security) 处理服务器无法启动或通信失败。
