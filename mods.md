# Veltrix Engine mods

A mod is a folder of assets and optional JVScript files loaded by a game at
runtime. The mod loader discovers `mods/` beside the project root and beside
the game executable. Each mod lives in its own folder and contains a `mod.json`
manifest.

## Create a mod

Launch the desktop workspace with no arguments, or use the CLI commands in the
standalone [Veltrix Mod Tools](../Veltrix%20Mod%20Tools/README.md):

```powershell
python "Veltrix Mod Tools\veltrix_mod_tools.py"
python "Veltrix Mod Tools\veltrix_mod_tools.py" create MyMod --name "My Mod"
python "Veltrix Mod Tools\veltrix_mod_tools.py" validate MyMod
python "Veltrix Mod Tools\veltrix_mod_tools.py" package MyMod
```

The UI opens its own Mod Editor with a scene hierarchy, basic object
inspector, primitive creation, save workflow, and a 3D viewport rendered
directly by Veltrix Engine. It does not launch the Dev editor. Mod scripts are
not executed in the Mod Editor; test them in a packaged game or other runtime
Engine application.

The starter folder looks like this:

```text
MyMod/
├─ mod.json
├─ README.md
├─ assets/
└─ scripts/
   └─ main.jvs
```

The tool validates the manifest and referenced paths before packaging. It
does not run mod code.

## Manifest

The runtime recognizes `enabled`, `scripts`, and `overrides`. Additional
metadata such as `name`, `version`, `author`, and `description` is for tools
and people:

```json
{
  "name": "My Mod",
  "version": "1.0.0",
  "author": "",
  "description": "",
  "enabled": true,
  "scripts": ["scripts/main.jvs"],
  "overrides": {
    "scripts/player.jvs": "scripts/custom_player.jvs"
  }
}
```

`scripts` may also be a single path. Only `.jvs` and `.jvscript` files are
loaded; Python files in a mod manifest are ignored. Each listed JVScript is
compiled and its `start` hook runs once when the mod loads. Its `update` hook
runs each game frame. For example:

```json
{
  "version": 1,
  "variables": {"elapsed": 0},
  "start": [
    {"op": "set_variable", "name": "loaded", "value": true}
  ],
  "update": [
    {"op": "set_variable", "name": "elapsed", "value": {"add": ["$elapsed", "$dt"]}}
  ]
}
```

JVScript hooks and operations are documented in the
[JVScript systems guide](./jvscript-systems.md). `overrides` maps a
project-relative JVScript path to a file inside the mod; later discovered mods
take precedence when resolving an overridden script. Mod script paths must stay
inside the mod folder.

## Install and test

Extract or copy the mod folder under `mods/` beside the project manifest or
game executable. The `mods/` directory contains mod folders, not loose
manifests. Start a test project and check the game console for load errors.
Disable a mod by setting `"enabled": false` in its manifest.

## Safety

Mods run inside the game process. JVScript uses the engine's declared
operations rather than importing arbitrary Python code, but a mod can still
change game state, load scenes, or use exposed engine systems. Only install
mods you trust.

The loader implementation in `veltrix_engine/scripting/mod_loader.py` is the
authority for runtime behavior.
