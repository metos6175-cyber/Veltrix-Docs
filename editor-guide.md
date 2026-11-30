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
- Use **Mode: 2D/3D** in the View menu to set the current scene's dimension. A 2D
  scene is saved with the scene file, opens in a single Front orthographic
  viewport, and makes scene Camera components use orthographic projection.
  Scenes without the dimension field remain 3D.

## Transform tools

- **1** — Move/Grab.
- **2** — Scale.
- **3** — Rotate.
- **4** — Hidden universal gizmo: move, scale, or rotate by dragging the matching handle. It has no toolbar button.
- **G** — start Grab/Move.
- **X** — toggle snapping.
- **[ / ]** — change grid size.
- **L** — lock or unlock selection.
- **Delete** — delete selection.

Use the Inspector for exact values. Viewport dragging is best for placement;
numeric fields are best for precision.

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

Click Play to run the current scene in the integrated engine. Gameplay receives
keyboard and mouse input; editor shortcuts are disabled except **Esc**. Scripts,
physics, audio and animations run in this mode. Play mode is a preview, not an
automatic save.

## VR projects

Choose **Type: VR** when creating a project, or enable **VR Stereo** on a
perspective Camera in the Inspector. The camera's IPD is stored with the scene.
The editor remains a desktop authoring tool; its normal viewport is not a
headset display. When OpenXR is unavailable, the standalone engine can show a
side-by-side desktop stereo preview for layout checks.

The standalone Windows engine runtime starts OpenXR when the active scene has
an enabled VR camera. It renders each runtime-provided eye view and uses the
runtime's recommended display timing. Install the project's `pyopenxr`
dependency and start an OpenXR runtime (for example SteamVR or Meta Link)
before launching the game. If OpenXR or a headset is unavailable, the runtime
logs a warning and continues with the desktop stereo preview. VR controller
poses, buttons, axes and haptics are available through the engine input API.

## Sound assets

Put sound files in the project's `audio/` folder. The Sound asset tab recognizes
`.wav`, `.mp3`, `.ogg`, `.flac` and `.m4a`; dragging a sound file from the
desktop into the viewport imports it and assigns it to the selected entity's
Audio Source component.

Audio decoding is provided by pyglet and available platform codecs. WAV is
supported by pyglet's built-in decoder; MP3 uses available platform codecs.
Veltrix Engine includes an OGG Vorbis decoder for mono/stereo audio and uses
`soundfile`/libsndfile for decoding.

## Inspector

Select an entity to see its components. Common components include Transform,
Mesh Renderer, Camera, lights, physics bodies/colliders, audio, UI, particles
and **JVScript**. Edit fields and save the scene. Use project-relative
paths. Existing Python scripts remain supported for compatibility. For a
complete no-Python gameplay workflow, read the
[JVScript guide](scripting.md).

### 2D Canvas scaling

Add a **Canvas** component and choose **Scale: Constant** to keep UI dimensions
in pixels, or cycle to **Scale: Screen** to scale the UI from a reference
resolution. Set the reference width and height in the Inspector. **Match W/H**
interpolates between matching the viewport width and height (`0` = width,
`1` = height); **Expand** fits the full reference canvas inside the viewport,
while **Shrink** fills the viewport and may crop the reference canvas. The
scale factor adjusts either mode. Full-screen canvases use the current game or
editor viewport size, so UI scales with the rendered view when its resolution
or aspect ratio changes. Existing scenes default to constant pixel size.

## Script editing workflow

Veltrix does not include an internal text editor. Create and edit project
scripts in Visual Studio Code or Visual Studio, then use **Files → Project →
Open Project in Code Editor** to open the current project folder. Save `.jvs`
or `.jvscript` files in the project, attach them through the **JVScript**
component, and press Play. The editor reloads the saved file when Play starts.
Existing `.py` files remain available to older projects.

For `.jvs` and `.jvscript` files, Python is not needed. Start with the
[JVScript user guide](scripting.md), which documents the current `JVScript 1 /
Preview` format, all supported actions and the test-version limitations.
