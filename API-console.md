# console

控制台日志与命名计时 API。

[脚本 API 参考](API-Script-Reference)

## 概述

`console` 将脚本诊断信息写入宿主配置的标准输出与标准错误流，并提供命名计时器用于粗略测量。它是基础设施 NativeType：`typeof console` 为 `"type"`，`new console()` 失败。

> [!TIP]
> 控制台输出经由宿主处理，因此相对开销较大。请避免在热路径中使用，仅用于诊断与开发。

## 方法

### `console.log(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | 否 | 要写入的零个或多个值，以可变参数形式传入。 |

**返回值**

`null`。

**行为**

将值写入标准输出。

**示例**

```javascript
console.log("loaded", 3);
return 0;
```

### `console.error(...values)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `values` | `any` | 否 | 要写入的零个或多个值，以可变参数形式传入。 |

**返回值**

`null`。

**行为**

将值写入标准错误。

**示例**

```javascript
console.error("invalid input", 42);
return 0;
```

### `console.time(label)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `label` | `string` | 是 | 计时器名称。与 `console.timeEnd` 使用相同名称。 |

**返回值**

`null`。

**行为**

启动命名计时器。

**示例**

```javascript
console.time("build");
return 0;
```

### `console.timeEnd(label)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `label` | `string` | 是 | 要停止的计时器名称。 |

**返回值**

`null`。

**行为**

停止命名计时器并写入经过的时间。

**示例**

```javascript
console.time("work");
var value = 20 + 22;
console.timeEnd("work");
return value; // 42
```
