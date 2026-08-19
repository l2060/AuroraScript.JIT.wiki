# OptimizeOptions

控制面向调试或优化代码生成的枚举。
> Controls debug-friendly or optimized code generation.

命名空间：`AuroraScript`。类型：enum。

> Namespace: `AuroraScript`. Kind: enum.

[返回 .NET Host API 参考](API-Host-Reference)

> [Back to .NET Host API Reference](API-Host-Reference)

## 用途

> Purpose

OptimizeOptions 是公开宿主类型。通过下方签名选择调用方式；对运行时对象、生命周期和异常，应由宿主在边界处明确处理。

> Controls debug-friendly or optimized code generation.

## 枚举值

> Enumeration Values

### `OptimizeOptions.Debug`

关闭内联和 JIT 优化，配合 Persistence 可获得完整调试符号。
> Disables inlining and JIT optimization; with Persistence it supports full debugging symbols.

**简单示例**

```csharp
var value = OptimizeOptions.Debug;
```

### `OptimizeOptions.Release`

启用内联和 JIT 优化以提高运行性能。
> Enables inlining and JIT optimization for higher runtime performance.

**简单示例**

```csharp
var value = OptimizeOptions.Release;
```
