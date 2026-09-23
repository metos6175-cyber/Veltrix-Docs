# Veltrix Engine documentation

Veltrix Engine is a Python game engine for 2D and 3D projects. This guide is written for people who are new to both Python and game engines.

## Recommended order

1. [Getting started](getting-started.md)
2. [Python scripting](scripting.md)
3. [Engine API reference](engine-api-reference.md)
4. [Scripting reference](scripting-reference.md)
5. [Script presets](script-presets.md)
6. [Water physics](water-physics.md), [mods](mods.md),

## Important words

- **Engine**: updates the game, draws frames, and handles input.
- **Scene**: a level or screen containing entities.
- **Entity**: a game object such as a player, camera, light, or door.
- **Component**: one capability attached to an entity.
- **Script**: Python code attached to an entity.
- **Frame**: one rendered image. `dt` (delta time) is seconds since the previous frame.

The public scripting API is implemented in `veltrix_engine/scripting/script_base.py`. Component implementations live in `veltrix_engine/`. If an old example disagrees with the source, prefer the source.

Python 3.9+ is required. See `requirements.txt` for dependency versions.
