# Special Values

内置缺失值。

[脚本 API 参考](API-Script-Reference)

## 概述

`null` 是语言字面量。宿主用户状态通过模块级 [`context`](Language-Guide#执行上下文) 绑定，不再使用 `$state`。可变 arity 使用 rest 参数（`...rest`），不再使用 `$args`。

> [!IMPORTANT]
> `CompileBlock` 参数名不能为空、重复，也不能使用 `global`。

## `null`

`null` 是表示有意缺失值的内置原始值。它为假值，可存入数组与对象，可直接比较。从 `null` 读取属性或索引会引发运行时错误。

```aurorascript
var selected = null;
if (selected == null) selected = "default";
return selected; // "default"
```
