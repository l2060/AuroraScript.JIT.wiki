# 注册已有的 .NET 类型

[首页](Home) › [进阶指南](进阶指南) › [宿主集成](宿主集成)

当一个现成类不适合参与源码生成时，可以在运行配置中按别名注册，明确授予构造或静态访问能力。

## 只开放静态工具

**`Program.cs`**

```csharp
using AuroraScript;
using AuroraScript.Runtime.Interop;

var options = EngineOptions.Default.WithRuntime(r =>
    r.RegisterCLRType(typeof(PackMath), "Carton", TypeAccess.Static));
var engine = new AuroraEngine(options);
using var domain = engine.CreateEmptyDomain(null);
using var block = engine.CompileBlock("return Carton.Count(27, 10);");
Console.WriteLine(block.Invoke(domain));

public static class PackMath
{
    public static int Count(int units, int size)
    {
        if (units < 0 || size <= 0) throw new ArgumentOutOfRangeException();
        return units / size + (units % size == 0 ? 0 : 1);
    }
}
```

**控制台输出**

```text
3
```

## 在两种接入方式间选择

| 需要的能力 | 优先选项 |
|---|---|
| 自己定义脚本成员名、继承、动态扩展 | `NativeType` |
| 按 CLR 公开成员使用现成库 | `RegisterCLRType` |
| 仅希望调用一小部分方法 | 建立窄接口的宿主类，只公开需要的能力 |

`TypeAccess` 提供构造、静态与其组合选项。别名只影响脚本引用名称。注册之前仍要评估公开方法能到达的外部状态，以及返回值是否带来额外访问能力。

普通 NativeType 引用按其已注册契约传递。把不被当前引擎接受的原生引用交给通用转换器，不能替代类型注册。

---

**相关内容**　[检查脚本到底能访问什么](能力与权限边界) · [ClrTypeRegistry 与 TypeAccess](宿主CLR注册表) · [NativeType 原生业务对象](原生类型)

上一篇 [编写和启用原生模块](原生模块)　·　[章节目录](宿主集成)　·　下一篇 [生成 native.global.as 声明文件](生成脚本声明)
