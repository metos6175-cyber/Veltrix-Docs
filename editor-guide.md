# Editor guide

## Main areas

- **Menu/toolbar**: file commands, scene commands and Play.
- **Hierarchy**: entities in the current scene.
- **Viewport**: the 3D/2D scene view.
- **Inspector**: properties and components of the selection.
- **Status/help area**: messages and active-tool hints.

## Camera

- Hold **RMB** and move the mouse to look around.
- Hold **RMB + W/A/S/D** to fly.
- Hold **RMB + Q/E** to move vertically.
- Use the mouse wheel while holding RMB to change fly speed.
- **F** focuses the selected entity.
- **Space** switches between single viewport and multi-view layout.

## Transform tools

- **1** — Move/Grab.
- **2** — Scale.
- **3** — Rotate.
- **G** — start Grab/Move.
- **X** — toggle snapping.
- **[ / ]** — change grid size.
- **L** — lock or unlock selection.
- **Delete** — delete selection.

Use the Inspector for exact values. Viewport dragging is best for placement; numeric fields are best for precision.

## Selection and files

- **Ctrl+A** selects all normal scene objects.
- **Ctrl+D** duplicates selection.
- **Ctrl+C / Ctrl+V** copies and pastes selection.
- **Ctrl+P** chooses a new parent; click it, or press Esc.
- **Ctrl+F** focuses Hierarchy search.
- **Ctrl+N / Ctrl+O / Ctrl+S** create, open and save.
- **Ctrl+Shift+S** saves as.
- **Ctrl+Z / Ctrl+Y** undo/redo.
- **Esc** cancels; while playing, it stops Play mode.

When a text field is focused, its input takes priority over editor shortcuts.

## Play mode

Click Play to run the current scene in the integrated engine. Gameplay receives keyboard and mouse input; editor shortcuts are disabled except **Esc**. Scripts, physics, audio and animations run in this mode. Play mode is a preview, not an automatic save.

## Inspector

Select an entity to see its components. Common components include Transform, Mesh Renderer, Camera, lights, physics bodies/colliders, audio, UI, particles and Python Script. Edit fields and save the scene. Use project-relative paths.

## Script workspace

The built-in script workspace can create, open, save and reload project scripts. Its shortcuts are **Ctrl+N**, **Ctrl+O**, **Ctrl+S**, **Ctrl+R**, **Ctrl+Z**, **Ctrl+Y**, and **Esc**.
