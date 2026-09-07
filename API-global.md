# global

编译器为当前脚本域提供的全局执行对象。

[脚本 API 参考](API-Script-Reference)

## 概述

`global` 是编译器为当前脚本域提供的全局对象。可通过它读取宿主注入的变量与函数，并提供显式名称模块查找以及已加载模块注册表。

脚本通常可直接按名称读取未被遮蔽的宿主全局变量。当显式对象访问更有用时再使用 `global`，例如局部变量遮蔽了所需名称时。

## 方法

### `global.getModule`

按显式 `@module` 名称返回已加载的模块。

```aurorascript
global.getModule(moduleName: string): object|null
```

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `moduleName` | `string` | Yes | `@module(NAME);` 声明的精确名称。 |

返回匹配的模块对象；当名称缺失、为匿名或未在当前脚本域加载时返回 `null`。该调用不会导入或编译源，也绝不会从文件名或路径推导名称。

已启用的原生模块已加载，可按其显式名称返回。未启用的原生模块仍不可用；`global.getModule` 不会授予或启用宿主能力。

```aurorascript
@module(MAIN);

export func timerModule() {
    return global.getModule("TIMER_LIB");
}
```

静态依赖请使用普通 `import`。`global.getModule` 用于动态显式名称查找。

## 属性

### `global.modules`

**Returns**

`object` — 当前脚本域中已加载模块的注册表。

> [!NOTE]
> 当前条目以规范化的绝对或虚拟源 `FullPath` 为键，包括匿名模块。显式 `@module` 名称与解析器相对的 `ModulePath` 不是额外的注册表键。`global.getModule(name)` 进行显式名称查找而不改变这些键。注册表用于诊断与高级集成，请勿在其内部形状上构建应用逻辑。

**示例**

```javascript
@module(MAIN);

export func moduleRegistry() {
    return global.modules;
}
```
