# global

编译器为当前脚本域提供的全局执行对象。

[脚本 API 参考](API-Script-Reference)

## 概述

`global` 是编译器为当前脚本域提供的全局对象。可通过它读取宿主注入的变量与函数，并暴露已加载模块的注册表。

脚本通常可直接按名称读取未被遮蔽的宿主全局对象。当需要显式对象访问时（例如局部变量遮蔽了所需名称）再使用 `global`。

## 属性

### `global.modules`

**返回值**

`object` — 当前脚本域中已加载模块的注册表。

> [!NOTE]
> 该注册表用于诊断与高级宿主集成。其内部布局并非稳定的应用数据结构，请勿在其结构上构建应用逻辑。

**示例**

```javascript
@module(MAIN);

export func moduleRegistry() {
    return global.modules;
}
```
