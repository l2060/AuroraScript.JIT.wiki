# AuroraScript for Visual Studio

Install AuroraScript language editing and source-level debugging support in Visual Studio.

Applies to **4.0.0**.

[Home](Home) · [Tooling](Tooling)

<details>
<summary>On this page</summary>

- [Installation](#installation)
- [Features](#features)
- [Common Questions](#common-questions)
- [Next steps](#next-steps)

</details>

## Installation

Obtain the released `.vsix`, double-click it to install, close running Visual Studio instances, and follow the installer. Reopen an `.as` file after installation.

```powershell
# Build the VSIX from source
dotnet build language-tools/AuroraScript.VisualStudio/AuroraScript.VisualStudio.csproj -c Release
```

Build the VSIX from source.

## Features

- Syntax coloring: open an `.as` file.
- IntelliSense: type `Array.`, `Path.`, a declared global, or an imported built-in module alias such as `fs.` / `http.`.
- Diagnostics: edit or save a script and inspect Error List.
- Hover: hover an API name.
- Definition, references, and rename: use the editor's standard commands.
- Built-in API navigation: invoke Go To Definition on a built-in object or member.
- Opt-in module metadata: `import files from "fs";` and `import web from "http";` provide alias-aware completion, hover, signatures, and built-in declaration navigation. Runtime availability still depends on host `EngineOptions.BuiltIns`.
- Script debugging: use `Persistence` with Debug optimization for source-level debugging.

## Common Questions

If coloring works but completion does not, verify that the VSIX version matches Visual Studio and that security software has not isolated the bundled language server. Source-level script debugging requires `CompilationMode.Persistence` and Debug settings; `OnlyRun` does not provide equivalent debug symbols.

## Next steps

- [Language Server](Tooling-Language-Server) for protocol capabilities.
- [Troubleshooting and Security](Troubleshooting-and-Security) for completion and debugging issues.
