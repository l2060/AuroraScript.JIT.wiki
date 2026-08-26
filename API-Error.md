# Error

可抛出的脚本错误值，附带捕获的调用栈。

[脚本 API 参考](API-Script-Reference)

## 概述

`Error` 创建可被 `throw` 的值。运行时保留消息与脚本调用栈，因此适合报告调用方无法继续处理的状况。

> [!TIP]
> 仅对真正不可恢复的情况抛出错误。预期的「未找到」结果通常更适合用 `null` 或约定的哨兵值表示。

## 构造函数

### `new Error(message)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `message` | `string` | 是 | 描述失败原因的文本。 |

**返回值**

`Error` — 可抛出的错误值，携带消息与捕获的脚本栈。

**示例**

```javascript
func requirePositive(value) {
    if (value <= 0) throw new Error("value must be positive");
    return value;
}

return requirePositive(3); // 3
```
