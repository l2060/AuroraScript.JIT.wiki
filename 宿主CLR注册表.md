# ClrTypeRegistry 与 TypeAccess

[首页](Home) › [API 查询](API查询) › [C# 宿主 API 查询](宿主API查询)

按别名管理反射暴露的 CLR 类型，明确允许构造还是只调用静态成员。

**本页**　[检查登记状态](#检查登记状态) · [ClrTypeRegistry](#clrtyperegistry) · [ClrType](#clrtype) · [ClrInstanceObject](#clrinstanceobject) · [TypeAccess](#typeaccess)

**命名空间**　`AuroraScript.Runtime.Interop`

**涉及类型**　`ClrTypeRegistry` · `ClrType` · `ClrInstanceObject` · `TypeAccess`

## 检查登记状态

**`Program.cs`**

```csharp
using AuroraScript;
using AuroraScript.Runtime.Interop;

var engine = new AuroraEngine(EngineOptions.Default);
var types = engine.ClrRegistry;
types.RegisterType(typeof(Price), "Price", TypeAccess.Static);
Console.WriteLine(types.TryGetClrType("Price", out _));
Console.WriteLine(types.UnregisterType("Price"));
Console.WriteLine(types.TryGetClrType("Price", out _));

public static class Price
{
    public static int Twice(int value) => value * 2;
}
```

**控制台输出**

```text
True
True
False
```

`TypeAccess.Constructor` 表示公开构造入口，`Static` 表示静态成员，`All` 组合两者。这里的实验只检查注册表，实际脚本调用见[注册已有的 .NET 类型](CLR互操作)。

`ClrType` 是暴露的类型描述，`ClrInstanceObject.Instance` 指向被包装的实例。移除注册前还需考虑已分发出去的对象引用。需要细粒度控制单个成员时，优先设计明确的原生导出。

## ClrTypeRegistry

```csharp
void RegisterType(Type type, string alias, TypeAccess access)
bool UnregisterType(string alias)
bool TryGetClrType(string alias, out ClrType descriptor)
void Dispose()
ClrTypeRegistry()
```

## ClrType

```csharp
void Construct(ScriptContext ctx, Span<ScriptDatum> args, ref ScriptDatum result)
```

## ClrInstanceObject

```csharp
readonly object Instance
```

## TypeAccess

**枚举值**　`Constructor` · `Static` · `All`

---

**相关内容**　[注册已有的 .NET 类型](CLR互操作) · [检查脚本到底能访问什么](能力与权限边界) · [ClrMarshaller 值转换](宿主值转换)

上一篇 [源码生成的导出元数据](宿主生成元数据)　·　[章节目录](宿主API查询)　·　下一篇 [ClrMarshaller 值转换](宿主值转换)
