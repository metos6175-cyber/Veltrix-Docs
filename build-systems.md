# Veltrix build systems

Build Settings can use the built-in `veltrix.default` backend or an external
build system package. The editor discovers packages from:

- `<project>/build_systems/<package>/build_system.json`
- `<project>/.veltrix/build_systems/<package>/build_system.json` (installed by the editor)
- `<engine>/build_systems/<package>/build_system.json`

Install a package from a folder or ZIP with **Build Settings → Install** or
**Folder**. The selected package ID is stored in the project's `build.build_system`
field, so the same project can be built from the command line and by another
editor installation.

## Manifest format

```json
{
  "schema_version": 1,
  "id": "example.zip",
  "name": "Example ZIP Builder",
  "version": "1.0.0",
  "description": "Creates a portable ZIP package.",
  "kind": "external",
  "command": ["python", "builder.py", "--project", "{project_root}"],
  "working_directory": "{build_system_dir}",
  "compatibility": {
    "min_engine_version": "1.0.0",
    "min_editor_version": "1.0.0"
  },
  "environment": {
    "MY_OUTPUT": "{output_dir}"
  }
}
```

`command` is an argument array and is executed without a shell. Relative
program/script paths are resolved from the package directory. Supported
placeholders are:

`{project_root}`, `{project_file}`, `{selection_file}`, `{output_dir}`,
`{engine_root}`, `{engine_version}`, `{editor_version}`,
`{build_system_dir}`, `{project_name}`, and `{build_exe}` (`1` or `0`).

The same values are also available as `VELTRIX_BUILD_*` environment variables.
The build system owns the complete build lifecycle; it may target any platform
or produce any output format. The editor only supplies project data and shows
the process output, so adding a backend does not require editing the editor or
engine source.

The compatibility block is checked by both the editor and
`tools/veltrix_build.py`. An incompatible package is not offered for selection.
