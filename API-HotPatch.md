# HotPatch

用于替换或增量更新模块的运行时热补丁 API。

[脚本 API 参考](API-Script-Reference)

## 概述

`HotPatch` 是在域运行时向模块应用新脚本源的基础设施 NativeType。`typeof HotPatch` 为 `"type"`。仅当宿主启用热重载时可用。

> [!NOTE]
> **[Native 函数](Native-Functions) 不可热补丁。** 增量或替换补丁均不能添加、覆盖或重定义 `native func`；修改 native 函数须重新完整构建模块。

两种方法对目标模块的处理方式不同：

- `replace` 清除目标模块的现有成员，然后应用新源。
- `incremental` 保留现有成员，仅添加或覆盖补丁声明的内容。

两种方法均可隐式（当前模块）或显式（按路径）指定目标模块。解析后的 `Source.FullPath` 选择目标；从不使用 `@module` 名称进行目标查找。

现有路径上的补丁不能声明不同的显式名称。可省略 `@module`，此时保留已加载模块对象及其现有显式名称。在另一路径复用相同显式名称属于冲突，而非重定向补丁的方式。

当解析路径不存在模块时，补丁会创建新模块。补丁省略 `@module` 时新模块为匿名；否则其显式名称不得在另一路径已被使用。

> [!CAUTION]
> 补丁中的顶层代码在应用补丁时执行。仅对受信任的脚本源与已验证的模块图使用 `HotPatch`。

## 方法

### `HotPatch.replace(...)`

**签名**

```text
HotPatch.replace(script: string, ignoreDepends?: boolean)
HotPatch.replace(modulePath: string, script: string, ignoreDepends?: boolean)
HotPatch.replace(modulePath: Path, script: string, ignoreDepends?: boolean)
```

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `modulePath` | `string` 或 `Path` | No | 目标模块路径。省略则补丁当前模块。相对值从当前模块 `Source.FullPath` 目录解析。 |
| `script` | `string` | Yes | 目标模块的完整替换源。 |
| `ignoreDepends` | `boolean` | No | 是否忽略依赖更新。 |

**Returns**

`null`。

**行为**

应用新源前会清除目标模块的现有成员，因此补丁省略的内容会消失。同路径替换省略 `@module` 不会移除已加载模块的显式名称。

**示例**

```javascript
@module(MAIN);

export func replaceSelf() {
    HotPatch.replace("@module(MAIN); export func run() { return 42; }");
    return 0;
}
```

```javascript
HotPatch.replace("./feature", "@module(FEATURE); export func run() { return 1; }");
```

```javascript
HotPatch.replace(Path.baseModule("feature.as"), "@module(FEATURE); export func run() { return 1; }");
```

### `HotPatch.incremental(...)`

**签名**

```text
HotPatch.incremental(script: string, ignoreDepends?: boolean)
HotPatch.incremental(modulePath: string, script: string, ignoreDepends?: boolean)
HotPatch.incremental(modulePath: Path, script: string, ignoreDepends?: boolean)
```

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `modulePath` | `string` 或 `Path` | No | 目标模块路径。省略则补丁当前模块。相对值从当前模块 `Source.FullPath` 目录解析。 |
| `script` | `string` | Yes | 增量补丁源。 |
| `ignoreDepends` | `boolean` | No | 是否忽略依赖更新。 |

**Returns**

`null`。

**行为**

保留现有成员。补丁中的声明会被添加，已存在的声明会被覆盖。

**示例**

```javascript
HotPatch.incremental("export func added() { return 7; }");
```

```javascript
HotPatch.incremental("./feature", "export func refresh() { return true; }");
```

`Path.baseModule(...)` 返回字符串并可直接命中 `string` Native 重载；`Path.of(...)` 返回的 `Path` 对象命中 `Path` Native 重载。其它动态参数形状仍由共享 `DynamicAdapter` 处理。
