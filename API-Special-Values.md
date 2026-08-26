# Special Values

内置缺失值与编译器提供的脚本上下文值。

[脚本 API 参考](API-Script-Reference)

## 概述

`null` 是语言字面量。`$state` 与 `$args` 不是构造函数或全局对象；由编译器提供，因此直接读取而非构造或调用。

> [!IMPORTANT]
> 这两个名称均不能用作 `CompileBlock` 参数名。

## `null`

`null` 是表示有意缺失值的内置原始值。它为假值，可存入数组与对象，可直接比较。从 `null` 读取属性或索引会引发运行时错误。

```aurorascript
var selected = null;
if (selected == null) selected = "default";
return selected; // "default"
```

## 上下文值

### `$state`

**Returns**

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

**Returns**

当前函数调用收到的全部参数的集合，可通过 `length` 与数值索引读取。

> [!TIP]
> 优先使用显式函数参数。仅当可变参数数量确实是函数约定的一部分时才使用 `$args`。

**示例**

```javascript
@module(MAIN);

export func last() {
    return $args[$args.length - 1];
}
```
