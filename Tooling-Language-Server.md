# Language Server

Add diagnostics, completion, navigation, formatting, and semantic highlighting to LSP clients.

Applies to **4.0.0**.

[Home](Home) · [Tooling](Tooling)

<details>
<summary>On this page</summary>

- [Starting the Server](#starting-the-server)
- [Workspace Behavior](#workspace-behavior)
- [Available Capabilities](#available-capabilities)
- [Next steps](#next-steps)

</details>

## Starting the Server

The project currently ships the language server as part of the Visual Studio extension. For custom integration, run the built executable as a stdio server and do not write non-LSP log text to its standard output.

```bash
dotnet run --project language-tools/AuroraScript.LanguageServer/AuroraScript.LanguageServer.csproj
```

## Workspace Behavior

The server indexes open files and workspace `.as` files. `@global();` declaration files supply diagnostics, completion, and navigation for host globals; they are not importable modules.

```aurorascript
@global();

declare func HOST_ADD(left, right);
declare const HOST_NAME;
```

The bundled runtime API catalog also describes the opt-in `fs` and `http` modules. A bare import such as `import files from "fs";` resolves editor metadata without creating a missing-file diagnostic and supplies alias-aware completion, hover, signature help, and built-in definition documents. This is tooling metadata only; the embedding host must still enable the module in `EngineOptions.BuiltIns` for execution.

## Available Capabilities

- Diagnostics: open an invalid `.as` file and let the client show diagnostics.
- Completion: request completion after `Array.` or an imported `fs` / `http` alias.
- Hover: hover `Path.join` for its signature and description.
- Definition: go to definition from an import name or function call.
- Formatting: invoke the client's Format Document command.

Related pages: [Language Guide](Language-Guide), [Script API](API-Script-Reference), and [Visual Studio extension](Tooling-Visual-Studio).

## Next steps

- [Language Guide](Language-Guide) for language semantics.
- [AuroraScript for Visual Studio](Tooling-Visual-Studio) for the packaged Visual Studio experience.
