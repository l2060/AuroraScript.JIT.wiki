# Proxy

动态拦截对象属性读写。

[脚本 API 参考](API-Script-Reference)

## 概述

`Proxy` 包装目标对象，并通过调用方提供的处理函数路由属性读写。可用于计算视图、访问日志或对现有对象的校验层。

> [!CAUTION]
> 处理函数必须明确且无递归副作用。在处理函数内无条件读写同一代理会导致无界重入。

## 构造函数

### `new Proxy(target, options)`

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `target` | `object` | 是 | 要包装的对象。 |
| `options` | `object` | 是 | 处理对象，必须同时提供 `get(obj, key)` 与 `set(obj, key, value)`。 |

**返回值**

`Proxy` — 代理对象。

**行为**

两个处理函数均为必需。缺少 `get` 或 `set` 的 options 对象属于无效构造。

**示例**

```javascript
var source = { count: 1 };
var proxy = new Proxy(source, {
    get: (obj, key) => obj[key],
    set: (obj, key, value) => { obj[key] = value; return value; }
});
proxy.count = 2;
return proxy.count; // 2
```
