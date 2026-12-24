# 接入 MCP 服务并核对脚本结果

[首页](Home) › [开发工具](开发工具)

在支持标准输入输出的客户端中运行仓库提供的 MCP 服务，查询签名并验证可信脚本。

**本页**　[构建和连接](#构建和连接) · [用三个请求自检](#用三个请求自检) · [按任务找工具](#按任务找工具) · [按语法查示例](#按语法查示例)

## 构建和连接

在仓库根目录执行下列命令。第二条命令给出客户端所需的绝对路径。

```powershell
dotnet build language-tools/AuroraScript.Mcp -c Release
(Resolve-Path language-tools/AuroraScript.Mcp/bin/Release/net10.0/AuroraScript.Mcp.dll).Path
```

在客户端新建本地标准输入输出服务。启动程序填 `dotnet`，参数只放上一步返回的 DLL 绝对路径。若客户端用 JSON 保存单个服务配置，可按这个形状填写，并按客户端要求放入相应的配置节点。

```json
{
  "command": "dotnet",
  "args": ["D:/work/AuroraScript.JIT/language-tools/AuroraScript.Mcp/bin/Release/net10.0/AuroraScript.Mcp.dll"]
}
```

连接后完成初始化，调用 `tools/list`。本版本共提供 20 个工具。`--execute` 供服务内部的执行进程使用，作为 MCP 服务启动时省略它。

## 用三个请求自检

下面给出 `tools/call` 的参数。若客户端直接显示工具菜单，只填写 `arguments` 对象里的字段即可。

**查询宿主重载**

```json
{"name":"aurora_get_host_api","arguments":{"path":"ScriptDomain.Execute"}}
```

检查结果是否包含接收 `ScriptDatum` 参数的重载。查脚本方法则使用 `aurora_get_runtime_api`，例如传入路径 `Array.push`。

**只编译**

```json
{"name":"aurora_check_script","arguments":{"mode":"block","source":"return 7 * 6;"}}
```

应得到 `valid` 为真且诊断为空。编译成功只能说明这个阶段没有报告错误。

**运行自己确认过的代码**

```json
{"name":"aurora_run_script","arguments":{"mode":"block","source":"return 7 * 6;"}}
```

确认 `success` 为真、`result` 为数字 42，再检查 `stdout`。工具调用完成和脚本执行成功需要分别判断。

## 按任务找工具

| 任务 | 可用工具 |
|---|---|
| 查看资料和语言能力 | `aurora_list_documents`、`aurora_get_document`、`aurora_get_guidance`、`aurora_list_features` |
| 搜索和读取 API | `aurora_search_runtime_api`、`aurora_get_runtime_api`、`aurora_get_host_api` |
| 核对项目原生声明 | `aurora_get_native_type`、`aurora_generate_native_declarations`、`aurora_validate_native_declarations` |
| 查询示例和诊断 | `aurora_list_examples`、`aurora_get_example`、`aurora_explain_diagnostic` |
| 编译与分析 | `aurora_check_script`、`aurora_analyze_script`、`aurora_validate_best_practices` |
| 按文件检查 | `aurora_check_file`、`aurora_build_workspace` |
| 执行可信样本 | `aurora_run_script`、`aurora_run_file` |

要查看[按类型分支](类型转换#按类型分支)的完整示例，可以请求以下主题。

```json
{"name":"aurora_get_guidance","arguments":{"topic":"type-match"}}
```

响应的 `source` 是可执行模块，`expected` 为 `[7, 7, 0, 0, 7]`。通过 `aurora_list_features` 查找 `expression.is` 可以查看语法。遇到匹配变量作用域错误时，用 `aurora_explain_diagnostic` 查询 [`AS2203`](编译诊断速查)。

执行工具不加载业务宿主包，也不提供热更新环境。原生实例、包权限、定制解析和补丁行为需要在目标宿主复测。服务使用的内置资料随项目单独发布，本套中文 Wiki 可以作为独立阅读与检索材料。

## 按语法查示例

调用 `aurora_list_features` 核对 `control.switch`、`expression.conditional` 等特性。调用 `aurora_get_document` 时传入 `id=api` 可查主题与特性的对应关系。

用 `aurora_get_guidance` 的 `topic` 选择 `null-operators`、`switch`、`loops`、`destructuring`、`bitwise-assignment` 或 `rethrow`。例如 `destructuring` 演示别名、剩余字段、跳项和交换，预期结果为 95。把可信示例的 `source`、`moduleName`、`methodName`、`arguments` 传给 `aurora_run_script`，核对 `result` 与 `expected`。

---

**相关内容**　[把问题交给 AI 时应提供哪些信息](与AI协作) · [让编辑器识别宿主类型](业务类型补全) · [检查脚本到底能访问什么](能力与权限边界)

上一篇 [让编辑器识别宿主类型](业务类型补全)　·　[章节目录](开发工具)　·　下一篇 [把问题交给 AI 时应提供哪些信息](与AI协作)
