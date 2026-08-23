# API Reference

Applies to **AuroraScript.JIT 4.0.0**.

[Documentation Home](Home)

This page is the entry point for AuroraScript's public contracts. The reference is split by audience and contract type, and every object or type has its own page instead of being collected into one long article.

## Reference Hubs

| Hub | Audience | Contents |
| --- | --- | --- |
| [Script API Reference](API-Script-Reference) | Script authors | Every script global, constructor, static member, and instance member. |
| [.NET Host API Reference](API-Host-Reference) | .NET host developers | Engine, configuration, domains, source resolution, CLR interop, runtime values, diagnostics. |
| [Typed Document (TDoc) Format](Typed-Document) | Both | Text syntax, type fidelity, read-only properties, CLR/CIL registration boundaries, script and host entry points. |
| [MCP Tools and Resources](Tooling-MCP) | AI clients and tooling | Tools, resources, inputs, outputs, and invocation examples. |

## By Task

- Look up a script object, method, or operator: [Script API Reference](API-Script-Reference).
- Configure compilation, optimization, or output: [.NET Host API Reference](API-Host-Reference#engine-and-configuration).
- Enable native file-system or HTTP capabilities: [BuiltInModules](API-Host-BuiltInModules), [fs](API-fs), and [http](API-http).
- Load scripts from files, memory, or a custom source: [.NET Host API Reference](API-Host-Reference#sources-and-resolution).
- Exchange values between scripts and C#: [.NET Host API Reference](API-Host-Reference#script-values-and-runtime-objects).
- Expose CLR types or callbacks to scripts: [.NET Host API Reference](API-Host-Reference#clr-interop-and-callbacks).
- Read or write typed documents: [TDoc script API](API-TDoc) and [TDoc format](Typed-Document).
- Diagnose compilation or runtime failures: [.NET Host API Reference](API-Host-Reference#serialization-diagnostics-and-exceptions).

## Page Conventions

Reference pages provide:

- the full public signatures exposed by the corresponding schema;
- parameter types, optionality, and descriptions;
- return values;
- boundary, exception, or lifecycle behavior where it matters;
- focused examples for common usage;
- links back to the relevant reference hub.

Script API examples are written in AuroraScript; host API examples are written in C#.

## See Also

- [Getting Started](Getting-Started)
- [Language Guide](Language-Guide)
- [Host Integration](Host-Integration)
- [Performance and Benchmarks](Performance-and-Benchmarks)
