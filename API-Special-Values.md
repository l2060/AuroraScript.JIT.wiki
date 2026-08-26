# $state 与 $args

脚本代码内可用的编译器提供的上下文值。

[脚本 API 参考](API-Script-Reference)

## 概述

`$state` 与 `$args` 不是构造函数或全局对象。它们是编译器提供的上下文值，因此直接读取，而非构造或调用。

> [!IMPORTANT]
> 两者均不能用作 `CompileBlock` 的参数名。

## 值

### `$state`

**返回值**

宿主创建 `ScriptDomain` 时提供的 `ScriptObject` 用户状态；无状态时返回 `null`。

**行为**

从脚本侧只读。将状态对象的形状视为与宿主的约定。

**示例**

```javascript
@module(MAIN);

export func userName() {
    return $state.Name;
}
```

### `$args`

**返回值**

当前函数调用收到的全部参数集合，可通过 `length` 与数值索引读取。

> [!TIP]
> 优先使用显式函数参数。仅当可变参数数量确实是函数契约的一部分时再使用 `$args`。

**示例**

```javascript
@module(MAIN);

export func last() {
    return $args[$args.length - 1];
}
```
