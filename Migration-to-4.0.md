# Migration to 4.0

Upgrade AuroraScript.JIT hosts and tooling from 3.x to 4.0.0 and validate compatibility.

Applies to **4.0.0**.

[Home](Home) · [Getting Started](Getting-Started)

<details>
<summary>On this page</summary>

- [Updating Packages and Tools](#updating-packages-and-tools)
- [Documentation Entry Changes](#documentation-entry-changes)
- [Module Identity and Naming](#module-identity-and-naming)
- [Upgrade Validation](#upgrade-validation)
- [Finding Change Details](#finding-change-details)
- [Next steps](#next-steps)

</details>

## Updating Packages and Tools

Update the NuGet package and global MCP tool to `4.0.0`, then rebuild the host project and scripts.

```bash
dotnet add package AuroraScript.JIT --version 4.0.0
dotnet tool update --global AuroraScript.Mcp --version 4.0.0
```

## Documentation Entry Changes

The README now retains only project introduction, installation, and a minimal example. Tutorials, complete APIs, benchmarks, MCP, Language Server, Visual Studio, and troubleshooting material live in this Wiki. The in-repository `documents/` folder remains the packaged machine-readable language material for tooling and MCP.

## Module Identity and Naming

Modules no longer receive a default name derived from their filename or resolver-relative path. A source without `@module(NAME);` is anonymous and remains fully usable through `import` or `include`. Add an explicit name only when host code calls `ScriptDomain.Execute`, `GetMethod`, or `GetModule`, or when script code dynamically calls `global.getModule`, for that module.

Compilation and runtime registration identify modules by normalized `ScriptSourceReference.FullPath`. Only explicit names are checked for conflicts, so same-named files in different directories are valid when they remain anonymous. Hot patches likewise target the exact resolved full path and cannot use an explicit name to select a module at another path.

Script code that previously read `global.modules["NAME"]` must use `global.getModule("NAME")`. The `global.modules` object now remains path-keyed only; `getModule` performs explicit-name lookup without creating duplicate registry entries and returns `null` for anonymous or missing modules.

The public runtime metadata shape also changed: replace `ScriptModule.ModulePath` and `ScriptModule.FullPath` reads with `ScriptModule.Source.ModulePath` and `ScriptModule.Source.FullPath`. `ScriptModule.Name` may be `null` for anonymous modules.

## Upgrade Validation

1. Restore and rebuild the host project.
2. Run existing script tests, especially module resolution, host globals, CLR registration, and hot-patch flows.
3. Add `@module` to every module addressed by host name APIs or script `global.getModule`; remove any dependency on filename-derived names or `global.modules["NAME"]`.
4. If using a custom resolver, confirm relative paths are based on the importing source and returned `FullPath` values are stable identities.
5. Update `ScriptModule` path access to use its `Source` reference.
6. If using `Persistence`, the VSIX, or debugging, verify the target .NET/Visual Studio environment meets the requirements.
7. Benchmark hot rules; do not treat historical absolute timings from another machine as a conclusion for the new version.

## Finding Change Details

Before and after upgrading, use this Wiki's object pages, the package schemas, and test results as the source of truth. Revalidate any code that depends on runtime implementation types not listed in the API reference; those types are not a long-term compatibility promise.

## Next steps

- [Getting Started](Getting-Started) to verify a minimal 4.0 host.
- [Troubleshooting and Security](Troubleshooting-and-Security) for upgrade failures.
