# JVScript support in Visual Studio and VS Code

JVScript is a strict JSON-based programming language with Veltrix runtime
operations. The engine includes the interpreter, project validator, and schema;
the companion VS Code extension provides a dedicated `JVScript` language mode
for `.jvs` and `.jvscript`.

## Visual Studio Code

Install the `Veltrix JVScript` extension from
`editors/vscode-jvscript`. From that directory, package it as a VSIX with
`npx @vscode/vsce package`, then choose **Extensions: Install from VSIX...** in
VS Code. Restart VS Code after installation. The extension registers both
file extensions with the dedicated `JVScript` language id, so the status bar
shows JVScript rather than JSON.

The extension provides JVScript syntax colors, bracket matching, formatting,
root-property and operation completions, diagnostics for invalid JSON,
unsupported versions, invalid `variables`, and unknown operations. It also
completes project-defined operation names and parameters from the file's
`systems` section. Use **Ctrl+Space** for completions. Snippets are available
with `jvs-script`, `jvs-action`, and `jvs-system`.

In another VS Code workspace, install the same VSIX; its language contribution
registers `.jvs` and `.jvscript` automatically. The extension carries its own
generated schema, so it does not depend on the Veltrix Editor being installed,
running, or shipped with Python source.

## Visual Studio 2022 or newer

JVScript source is strict JSON, so Visual Studio uses its built-in JSON Editor
for syntax colors, formatting, and JSON Schema IntelliSense. Associate the
extensions once:

1. Open **Tools > Options > Text Editor > File Extension**.
2. Add `jvs`, choose **JSON Editor**, and select **Add**.
3. Repeat for `jvscript`.
4. Add a `$schema` property to the JVScript file pointing to
   `veltrix_engine/scripting/jvscript/jvscript.schema.json` in the engine
   install. In a source checkout, use the relative path shown below.

For example, a script in the repository's top-level `scripts` folder can use:

```json
{
  "$schema": "../editors/vscode-jvscript/schemas/jvscript.schema.json",
  "version": 1,
  "update": []
}
```

Adjust the relative path for scripts in other folders. Visual Studio shows
these files in its JSON Editor (not a separate JVScript language service);
the schema supplies built-in operations and structure, while dynamic
project-defined system completion is provided by the VS Code extension. The
engine ignores the optional `$schema` metadata field.

The schema is also shipped beside the engine package. `get_jvscript_schema_path()`
from `veltrix_engine.core.project.path_utils` resolves it from a source install,
a frozen `_MEIPASS` bundle, or a compiled `.pyc` package beside the editor. This
means the engine's JVS metadata does not require `.py` source files.

## Keep the schema current

The built-in action and expression names are generated from the runtime tables
in `veltrix_engine/scripting/jvscript/operations.py` and `runtime.py`. After
adding engine operations, regenerate both the VS Code extension schema and the
schema shipped with the engine package:

```powershell
python tools/generate_jvscript_schema.py
```

Project-defined operations declared in `systems` are accepted and offered by
the VS Code completion helper without changing the built-in operation table.
The engine's PyInstaller game build explicitly includes the packaged schema as
data, including in sourceless/optimized builds.

## Python API support in VS Code and Visual Studio

The engine also ships type stubs (`.pyi`) for its public Python API. Install the
Python extension/Pylance in VS Code or the Python workload in Visual Studio,
then select the same Python environment used by the editor or engine.
`pyrightconfig.json` already configures the API search path.

For development, keep scripts as `.py` so the editor can display their source.
Release builds may use `.pyc`; Veltrix supports CPython bytecode at runtime.
The bundled `.pyi` files provide autocomplete and type information even when
runtime Python source is not distributed. Keep `veltrix_engine/py.typed` and
`veltrix_engine/scripting/*.pyi` in engine distributions and update stubs when
public runtime APIs change.
