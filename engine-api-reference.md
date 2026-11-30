# Engine API reference

This page is for scripts used by the released EXE. You do not start the
engine from Python: attach a Python Script component in the Inspector and the
editor loads the script when Play mode starts.

This page maps the stable, beginner-facing API. The source tree is authoritative.

## Behaviour

Module: `veltrix_engine.scripting.script_base`.

`Behaviour` is the recommended base class for gameplay scripts.

| Member | Purpose |
|---|---|
| `entity` / `gameObject` | Entity receiving the script |
| `transform` | Entity Transform component |
| `scene` | Current scene |
| `engine` | Engine instance |
| `input` | Script-friendly input helper |
| `time` | Time values such as `delta_time` |
| `audio` | Audio manager facade |
| `get_component(type)` | Return component or `None` |
| `require_component(type)` | Return component or raise an error |
| `find_entity_by_name(name)` | Find one scene entity |
| `find_entities_by_tag(tag)` | Find matching entities |
| `instantiate(template, position, rotation, parent)` | Spawn entity/prefab |
| `destroy(target, delay)` | Remove an entity |
| `set_active(value)` | Enable/disable entity |
| `start_coroutine(generator)` | Run a generator over time |
| `invoke(method, delay)` | Call once later |
| `invoke_repeating(method, delay, repeat_rate)` | Call repeatedly |
| `emit_event(name, *args, **kwargs)` | Publish event |
| `on_event(name, callback)` | Subscribe; returns unsubscribe function |

## Scene and Entity

Modules: `veltrix_engine.core.scene`, `veltrix_engine.core.entity`.

Common scene operations are `get_entity_by_name(name)`, `get_all_entities()`, `get_entities_by_tag(tag)`, `get_entities_by_layer(layer)`, and `destroy_entity(entity)`. Entities commonly provide `name`, `scene`, `enabled`, `add_component`, `remove_component`, and `get_component`.

## Transform and vectors

Modules: `veltrix_engine.core.transform`, `veltrix_engine.math.vector3`.

`Transform.position`, `rotation`, and `scale` are `Vector3` values. Useful operations include `Vector3.zero()`, `up()`, `forward()`, `magnitude()`, `normalize()`, `distance_to(other)`, `lerp(other, alpha)`, `dot(other)`, and `cross(other)`.

## Input

Module: `veltrix_engine.input.input_manager`.

```python
from veltrix_engine.input.input_manager import Key, MouseButton

self.input.is_key_pressed(Key.SPACE)
self.input.is_key_just_pressed(Key.E)
self.input.is_key_just_released(Key.E)
self.input.is_mouse_button_pressed(MouseButton.LEFT)
self.input.get_mouse_position()
self.input.get_mouse_delta()
self.input.get_mouse_scroll_delta()
```

Use “just pressed” for one-time actions and “pressed” for continuous movement.

For OpenXR-enabled perspective cameras, the same input manager exposes
headset/controller state and haptics:

```python
from veltrix_engine.input.input_manager import VRButton, VRHand

if self.input.vr_running:
    hand_pose = self.input.get_vr_controller_pose(VRHand.RIGHT)
    if self.input.is_vr_button_just_pressed(VRHand.RIGHT, VRButton.TRIGGER):
        self.input.trigger_vr_haptic(VRHand.RIGHT, duration=0.08)
```

Check `self.input.vr_available` before presenting VR-specific UI. The
standalone Windows runtime needs a working OpenXR runtime and `pyopenxr`;
without them, ordinary keyboard/mouse input remains available.

## Component families

Components are located in `rendering`, `physics`, `audio`, `ui`, `resources`, `network`, and `ai`. Read the corresponding class and its docstring for constructor fields; do not guess field names from old examples. Components are registered for scene/editor serialization.

## Main component API available in the EXE

The public package exports the core types used by scripts and scene data:
`Engine`, `Scene`, `Entity`, `Component`, `Transform`, `Vector3`,
`Mesh`, `MeshRenderer`, `Material`, `Camera`, `CameraComponent`,
`DirectionalLightComponent`, `PointLightComponent`,
`SpotLightComponent`, `ParticleSystemComponent`,
`PythonScriptComponent`, `AudioManager`, `PhysicsManager`,
`RigidBody2D`, `RigidBody3D`, `BoxCollider2D`, `CircleCollider2D`,
`BoxCollider3D`, `SphereCollider3D`, `CanvasComponent`,
`UIPanelComponent`, `UITextComponent`, and `UIButtonComponent`.

Use the matching component in the Inspector rather than constructing engine
objects manually. For a script, use `self.get_component(Type)` or
`self.require_component(Type)`. The exact editable fields are defined by
the selected component and are visible in the Inspector.

## API safety rules

- Run gameplay API calls during Play mode unless a component explicitly
  supports editor preview.
- Use `dt` for movement and timers.
- Check optional components and entity references for `None`.
- Prefer project-relative paths for assets and scripts.
- Do not change an entity's Transform every frame when a dynamic physics body
  should control its motion; apply forces or velocity through physics.
