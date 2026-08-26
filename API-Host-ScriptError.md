# ScriptError

通过运行时异常和脚本值暴露的脚本级错误对象。

命名空间：`AuroraScript.Runtime.Types`。种类：class。

[返回 .NET Host API 参考](API-Host-Reference)

## 概述

通过运行时异常和脚本值暴露的脚本级错误对象。

## 快速参考

`ScriptError` 的最小用法。

```javascript
@module(MAIN);

export func run() {
    throw new Error("invalid input");
}
```

## 属性

### `Message`

```csharp
string Message
```

**参数**

无。

**返回值**

返回 `string`。

### `StackTrace`

```csharp
AuroraStackTrace[] StackTrace
```

**参数**

无。

**返回值**

返回 `AuroraStackTrace[]`。
