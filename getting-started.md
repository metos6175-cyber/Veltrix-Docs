# Getting started with the released EXE

This guide is for the packaged Veltrix Editor. It does not require Python or terminal commands.

## Open a project

Start the Veltrix Editor EXE. Open an existing project from the File menu, or create a new project using the project command available in your build. Keep scenes, assets and scripts inside the project folder.

## Create and save a scene

Create a new scene, add an Entity, and save it immediately with **Ctrl+S**. The scene file stores entities and component settings.

## Build a simple scene

1. Add a camera and make sure it is active.
2. Add a light if the scene uses lit materials.
3. Add a mesh/entity and set its Transform in the Inspector.
4. Save the scene.
5. Press the editor Play button.
6. Press **Esc** to stop Play mode.

## Normal workflow

Create/open a scene, add entities, select them in the Hierarchy, edit components in the Inspector, save, play, test, stop, and save again. Changes made while playing are runtime changes.

## Add a script

Use JVScript (`.jvscript`/`.jvs`) for gameplay scripts. It includes operations
for input, entities, physics, UI, audio, networking, saving and scene control,
and does not need Python code. Add the **JVScript** component and choose the
asset in the Inspector. Existing `.py` scripts remain supported for project
compatibility. See [JVScript](scripting.md) for the scripting guide. Scripts
normally run in Play mode.

## Assets

Use project-relative asset paths. Keep models, textures, audio and scripts inside the project so the EXE can find them on another computer.
