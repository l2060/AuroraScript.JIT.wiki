# Tooling

Choose the AuroraScript MCP server, language server, or Visual Studio extension for your workflow.

Applies to **4.0.0**.

[Home](Home)

<details>
<summary>On this page</summary>

- [Tool Directory](#tool-directory)
- [Security note](#security-note)
- [Next steps](#next-steps)

</details>

## Tool Directory

AuroraScript language tooling lives in `language-tools/` in the repository. The tools share parsing, semantic indexing, diagnostics, and definition support; their language materials come from the packaged `documents/` directory.

- [MCP Server](Tooling-MCP): provides documentation, API lookup, validation, and execution capabilities to AI clients.
- [Language Server](Tooling-Language-Server): provides diagnostics, completion, hover, and navigation to LSP clients.
- [Visual Studio Extension](Tooling-Visual-Studio): provides script editing, navigation, and debugging integration.

## Security note

> [!WARNING]
> Tools can process scripts and potentially local files. Enable configurations capable of execution or file access only for trusted workspaces.

## Next steps

- [MCP Server](Tooling-MCP) for AI-assisted documentation, checks, and execution.
- [Language Server](Tooling-Language-Server) for LSP integration.
- [AuroraScript for Visual Studio](Tooling-Visual-Studio) for the VSIX workflow.
