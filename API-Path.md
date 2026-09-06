# Path

支持协议的路径值，含静态文本辅助方法与可变实例方法。

[脚本 API 参考](API-Script-Reference)

## 概述

`Path` 仅操作路径文本。它规范化分隔符、点段以及 `mem://app/main.as` 这类协议路径，但从不访问文件系统，因此没有任何方法检查路径是否存在。`typeof` 返回 `"Path"`；宿主 `ScriptDatum.Kind` 仍为 `Object`。`Path.isPath(value)` 仍是谓词辅助方法。

API 的两部分行为不同：

- 静态方法接受路径文本或 `Path`，大多返回规范化的 `string`。
- 实例方法原地变更接收者并返回同一 `Path`，因此可链式调用。

`Path` 实例方法由 NativeType 生成器注册在独享的冻结原型上，并保持不可枚举。因此 `path.append(...)` 等动态调用正常工作，而 `Object.keys(path)` 不会把这些方法作为实例自有键返回。

`Path.of`、`path.append` 和 `path.reset` 的常用纯字符串形式在最多三个参数时可由编译器直接调用 Core，并在后续链式调用中保留具体 `Path` 类型；`append` 会选择固定的一段、两段或三段 `AppendCore` 重载。更多片段、以 `Path` 作为片段、展开参数或未知成员名会使用动态适配器；例如拼错的 `path.appent(...)` 不会被当作原生方法绑定。

> [!NOTE]
> `Path.baseModule`、`Path.currentFile` 与 `Path.currentDirectory` 需要模块上下文。在模块外调用时返回 `null`。

## 快速参考

| Member | Returns | 摘要 |
| --- | --- | --- |
| `new Path([root], ...segments)` | `Path` | 创建规范化的可变路径。 |
| `Path.of(root, ...segments)` | `Path` | 创建规范化的可变路径。 |
| `Path.isPath(value)` | `boolean` | 报告值是否为 `Path`。 |
| `Path.join(root, ...segments)` | `string` | 连接并规范化段。 |
| `Path.baseModule(...segments)` | `string` | 将段连接到当前模块目录。 |
| `Path.normalize(path)` | `string` | 规范化分隔符与点段。 |
| `Path.directoryName(path)` | `string` | 路径的父目录。 |
| `Path.fileName(path)` | `string` | 路径的最终段。 |
| `Path.extName(path)` | `string` | 路径的扩展名，含点。 |
| `Path.protocol(path)` | `string` | 路径的协议方案。 |
| `Path.changeExt(path, extension)` | `string` | 更改或添加扩展名。 |
| `Path.isRooted(path)` | `boolean` | 报告路径是否已根化或带协议。 |
| `Path.isUnderRoot(root, path)` | `boolean` | 报告路径是否在根之下。 |
| `Path.currentFile()` | `string` | 当前模块的完整路径。 |
| `Path.currentDirectory()` | `string` | 当前模块的目录。 |
| `path.append(...segments)` | `Path` | 原地追加段。 |
| `path.reset(root, ...segments)` | `Path` | 原地替换当前路径。 |
| `path.changeExt(extension)` | `Path` | 原地更改扩展名。 |
| `path.directoryName()` | `string` | 当前路径的父目录。 |
| `path.fileName()` | `string` | 当前路径的最终段。 |
| `path.extName()` | `string` | 当前路径的扩展名。 |
| `path.protocol()` | `string` | 当前路径的协议方案。 |
| `path.clone()` | `Path` | 将路径复制到新的 `Path`。 |
| `path.toString()` | `string` | 规范化的路径文本。 |

## 构造函数

### `new Path([root], ...segments)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `root` | `string` or `Path` | No | 结果起始的根路径。 |
| `segments` | `string` or `Path` | No | 额外段，以可变参数传入。 |

**Returns**

`Path` — 可变、已规范化的路径。

**示例**

```javascript
var path = new Path("mem://app/scripts", "..", "main.as");
return path.toString(); // mem://app/main.as
```

## 方法

### `Path.of(root, ...segments)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `root` | `string` or `Path` | Yes | 结果起始的根路径。 |
| `segments` | `string` or `Path` | No | 额外段，以可变参数传入。 |

**Returns**

`Path` — 可变、已规范化的路径。

**行为**

与构造函数等价，在表达式内通常更易读。

**示例**

```javascript
return Path.of("assets", "ui", "icon.png").toString(); // assets/ui/icon.png
```

### `Path.isPath(value)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `value` | `any` | Yes | 要检查的值。 |

**Returns**

`boolean` — 值是否为 `Path` 对象。

**行为**

仅路径文本是 `string`，因此 `Path.isPath("assets")` 为 `false`。

**示例**

```javascript
return Path.isPath(new Path("scripts")); // true
```

### `Path.join(root, ...segments)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `root` | `string` or `Path` | Yes | 起始路径。 |
| `segments` | `string` or `Path` | No | 要连接的段，以可变参数传入。 |

**Returns**

`string` — 连接并规范化后的路径文本。

**行为**

纯文本操作；从不访问文件系统。

**示例**

```javascript
return Path.join("scripts", "shared", "main.as"); // scripts/shared/main.as
```

### `Path.baseModule(...segments)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `segments` | `string` or `Path` | No | 相对于当前模块源目录的段。 |

**Returns**

`string` — 规范化的路径，模块上下文外为 `null`。

**示例**

```javascript
@module(MAIN);

export func assetPath() {
    return Path.baseModule("../assets", "config.json");
}
```

### `Path.normalize(path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 要规范化的路径文本或 `Path`。 |

**Returns**

`string` — 分隔符已规范化且点段已解析的文本。

**示例**

```javascript
return Path.normalize("assets/../scripts/main.as"); // scripts/main.as
```

### `Path.directoryName(path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 路径文本或 `Path`。 |

**Returns**

`string` — 父目录路径。

**示例**

```javascript
return Path.directoryName("assets/ui/icon.png"); // assets/ui
```

### `Path.fileName(path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 路径文本或 `Path`。 |

**Returns**

`string` — 最终路径段。

**示例**

```javascript
return Path.fileName("assets/ui/icon.png"); // icon.png
```

### `Path.extName(path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 路径文本或 `Path`。 |

**Returns**

`string` — 最终段的扩展名，含前导点；无扩展名时为空字符串。

**示例**

```javascript
return Path.extName("assets/ui/icon.png"); // .png
```

### `Path.protocol(path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 路径文本或 `Path`。 |

**Returns**

`string` — 不含尾随分隔符的协议方案；非协议路径为空字符串。

**示例**

```javascript
return Path.protocol("mem://app/main.as"); // mem
```

### `Path.changeExt(path, extension)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 原始路径。 |
| `extension` | `string` or `Path` | Yes | 新扩展名，可带或不带前导点。 |

**Returns**

`string` — 扩展名已更改或添加的规范化路径文本。

**示例**

```javascript
return Path.changeExt("scripts/main", "as"); // scripts/main.as
```

### `Path.isRooted(path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `path` | `string` or `Path` | Yes | 路径文本或 `Path`。 |

**Returns**

`boolean` — 路径是否已根化或带有协议方案。

**示例**

```javascript
return Path.isRooted("mem://app/main.as"); // true
```

### `Path.isUnderRoot(root, path)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `root` | `string` or `Path` | Yes | 根路径。 |
| `path` | `string` or `Path` | Yes | 要检查的路径。 |

**Returns**

`boolean` — 规范化后的路径是否位于规范化后的根之下。

**行为**

两个参数都会先规范化，因此无法用 `..` 段在未被检测的情况下逃出根。这对宿主提供的路径做包含性检查很有用。

**示例**

```javascript
return Path.isUnderRoot("scripts", "scripts/shared/main.as"); // true
```

### `Path.currentFile()`

**参数**

无。

**Returns**

`string` — 当前模块的完整路径，模块上下文外为 `null`。

**示例**

```javascript
@module(MAIN);

export func location() {
    return Path.currentFile();
}
```

### `Path.currentDirectory()`

**参数**

无。

**Returns**

`string` — 当前模块的目录，模块上下文外为 `null`。

**示例**

```javascript
@module(MAIN);

export func directory() {
    return Path.currentDirectory();
}
```

### `path.append(...segments)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `segments` | `string` or `Path` | No | 要追加的段，以可变参数传入。 |

**Returns**

`Path` — 本路径。

**行为**

原地变更接收者，然后规范化结果。

**示例**

```javascript
var path = new Path("assets");
return path.append("ui", "icon.png").toString(); // assets/ui/icon.png
```

### `path.reset(root, ...segments)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `root` | `string` or `Path` | Yes | 新根路径。 |
| `segments` | `string` or `Path` | No | 额外段，以可变参数传入。 |

**Returns**

`Path` — 本路径。

**行为**

丢弃当前文本并原地替换，因此可在循环中复用同一 `Path` 实例。

**示例**

```javascript
var path = new Path("old");
return path.reset("new", "main.as").toString(); // new/main.as
```

### `path.changeExt(extension)`

**参数**

| Name | Type | Required | 说明 |
| --- | --- | --- | --- |
| `extension` | `string` or `Path` | Yes | 新扩展名，可带或不带前导点。 |

**Returns**

`Path` — 本路径。

**行为**

原地更改或添加扩展名。

**示例**

```javascript
var path = new Path("scripts/main");
return path.changeExt("as").toString(); // scripts/main.as
```

### `path.directoryName()`

**参数**

无。

**Returns**

`string` — 当前路径的父目录。

**示例**

```javascript
return new Path("mem://app/main.as").directoryName(); // mem://app
```

### `path.fileName()`

**参数**

无。

**Returns**

`string` — 当前路径的最终段。

**示例**

```javascript
return new Path("mem://app/main.as").fileName(); // main.as
```

### `path.extName()`

**参数**

无。

**Returns**

`string` — 当前路径的扩展名，含前导点；无扩展名时为空字符串。

**示例**

```javascript
return new Path("mem://app/main.as").extName(); // .as
```

### `path.protocol()`

**参数**

无。

**Returns**

`string` — 当前路径不含尾随分隔符的协议方案；非协议路径为空字符串。

**示例**

```javascript
return new Path("mem://app/main.as").protocol(); // mem
```

### `path.clone()`

**参数**

无。

**Returns**

`Path` — 持有相同文本的新 `Path`。

**行为**

实例方法会原地变更，因此交给可能修改路径的代码前先 clone。

**示例**

```javascript
var original = new Path("scripts/main.as");
var copy = original.clone();
copy.changeExt("json");
return original.toString(); // scripts/main.as
```

### `path.toString()`

**参数**

无。

**Returns**

`string` — 规范化的路径文本。

**示例**

```javascript
return new Path("assets", "..", "scripts/main.as").toString(); // scripts/main.as
```
