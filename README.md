# Veltrix Engine - User Documentation

Veltrix is a 2D/3D game editor with an integrated engine. This documentation
is written for game creators: it explains the editor, scenes, components and
gameplay scripting. The released application does not require a terminal for
normal use.

## Where to start

- [Getting started](getting-started.md) - your first project, scene and Play mode.
- [Editor guide](editor-guide.md) - interface, tools, shortcuts and saving.
- [JVScript scripting manual](scripting.md) - complete guide to `.jvs` and
  `.jvscript`, including commands, expressions and engine systems.
- [JVScript editor setup](vscode-scripting.md) - IntelliSense, snippets and
  schema validation in Visual Studio and VS Code.
- [Scripting reference](scripting-reference.md) - Python API reference for
  projects that still use Python scripts.
- [Engine API](engine-api-reference.md) - components and engine features.
- [Script presets](script-presets.md) - ready-made behaviours.
- [Mods](mods.md) - create, validate, and install runtime mods.
- [Troubleshooting](troubleshooting.md) - common problems and solutions.

## Which scripting path should I choose?

Want to build a game using the engine's built-in script language? Start with
the [JVScript scripting manual](scripting.md). JVScript uses a JSON-like format
and supports gameplay logic, input, audio, physics, networking, scenes,
reusable modules, events and UI.

Existing projects can continue using Python scripts. Their engine API is
documented in the [scripting reference](scripting-reference.md).

## Basic terms

- **Project** - the folder containing scenes, assets and scripts.
- **Scene** - a saved level, menu or other game screen.
- **Entity** - an object in a scene.
- **Component** - a feature attached to an entity.
- **Inspector** - the properties panel for the selected entity.
- **Play mode** - the running game preview inside the editor.
