# HotPatch

用于替换或增量更新模块的运行时热补丁 API。

[脚本 API 参考](API-Script-Reference)

## 概述

`HotPatch` 是静态对象，可在域运行时向模块应用新脚本源码。仅当宿主启用热重载时可用。

两种方法对目标模块的处理方式不同：

- `replace` 清除目标模块的现有成员，然后应用新源码。
- `incremental` 保留现有成员，仅添加或覆盖补丁中声明的内容。

两种方法均可隐式指定目标模块（当前模块），或显式通过路径指定。

> [!CAUTION]
> 补丁中的顶层代码会在应用补丁时执行。请仅对受信任的脚本源与已验证的模块图使用 `HotPatch`。

## 方法

### `HotPatch.replace(...)`

**签名**

```text
HotPatch.replace(script: string, ignoreDepends?: boolean)
HotPatch.replace(modulePath: string, script: string, ignoreDepends?: boolean)
```

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `modulePath` | `string` | 否 | 目标模块路径。省略则补丁当前模块。相对值从当前模块 `FullPath` 目录解析。 |
| `script` | `string` | 是 | 目标模块的完整替换源码。 |
| `ignoreDepends` | `boolean` | 否 | 是否忽略依赖更新。 |

**返回值**

`null`。

**行为**

应用新源码前会清除目标模块的现有成员，因此补丁未包含的内容会消失。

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

### `HotPatch.incremental(...)`

**签名**

```text
HotPatch.incremental(script: string, ignoreDepends?: boolean)
HotPatch.incremental(modulePath: string, script: string, ignoreDepends?: boolean)
```

**参数**

| 名称 | Type | 必填 | 说明 |
| --- | --- | --- | --- |
| `modulePath` | `string` | 否 | 目标模块路径。省略则补丁当前模块。相对值从当前模块 `FullPath` 目录解析。 |
| `script` | `string` | 是 | 增量补丁源码。 |
| `ignoreDepends` | `boolean` | 否 | 是否忽略依赖更新。 |

**返回值**

`null`。

**行为**

保留现有成员。补丁中的声明会被添加；已存在的声明会被覆盖。

**示例**

```javascript
HotPatch.incremental("export func added() { return 7; }");
```

```javascript
HotPatch.incremental("./feature", "export func refresh() { return true; }");
```
