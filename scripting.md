# Python scripting in the Veltrix EXE

This is the complete beginner guide to gameplay scripting in the released
Veltrix Editor. You write a Python file inside your project, attach it with a
Python Script component, and the integrated engine runs it in Play mode.

You do not start the engine from the command line. The editor loads scripts
through the Inspector.

## 1. The script workflow

1. Open your project in the Veltrix EXE.
2. Open the built-in Script Workspace or create a `.py` file in the project.
3. Write a class that inherits from `Behaviour`.
4. Save the file.
5. Select an entity in the Hierarchy.
6. Add a **Python Script** component.
7. Choose your script path in the Inspector.
8. Press Play.
9. Read the status/error output if the script does not load.

A script is not a scene by itself. It is behaviour attached to an entity.
The entity needs the components that the script expects. For example, movement
needs a Transform, and force-based movement needs a rigid body.

## 2. Your first script

Create a file named `spin.py`:

```python
from veltrix_engine.scripting.script_base import Behaviour


class Spin(Behaviour):
    speed: float = 90.0

    def start(self):
        print("Spin started on", self.entity.name)

    def update(self, dt):
        self.transform.rotation.y += self.speed * dt
```

Attach it to an object with a Transform and press Play. The `speed` field is
annotated as a float, so the Inspector can expose it for editing.

### What each line means

- `from ... import Behaviour` imports the base class.
- `class Spin(Behaviour)` defines a script Veltrix can load.
- `speed = 90.0` is an editable default value.
- `start()` runs once when the runtime starts.
- `update(dt)` runs once per frame.
- `dt` is the time since the previous frame, in seconds.
- `self.transform` is the Transform of the entity carrying the script.

## 3. Python basics you need

### Variables and types

```python
name = "Player"       # str: text
lives = 3             # int: whole number
speed = 5.0           # float: decimal number
alive = True           # bool: True or False
target = None          # no object assigned yet
```

Python decides a variable's type from its value. Use clear names and do not
use a value before checking that it is not `None`.

### Conditions

```python
if self.speed > 10:
    print("Fast")
elif self.speed > 0:
    print("Moving")
else:
    print("Stopped")
```

Indentation is syntax in Python. Use four spaces consistently.

### Functions

```python
def damage(current_health, amount):
    return max(0, current_health - amount)
```

A function performs a reusable task. A method is a function inside a class.

### Lists and loops

```python
weapons = ["sword", "bow", "wand"]

for weapon in weapons:
    print(weapon)
```

Use loops for collections, but avoid doing expensive work over every entity on
every frame unless it is necessary.

### Classes and self

```python
class Counter(Behaviour):
    count: int = 0

    def add_one(self):
        self.count += 1
```

`self` means the current script object. Fields and methods belonging to the
script are accessed through `self`.

## 4. Script lifecycle

Use only the methods you need:

```python
class Example(Behaviour):
    def start(self):
        # Called once after the script is bound to its entity.
        pass

    def update(self, dt):
        # Called every rendered frame.
        pass

    def fixed_update(self, dt):
        # Use for fixed-step physics logic.
        pass

    def late_update(self, dt):
        # Called after normal frame updates.
        pass

    def on_enable(self):
        pass

    def on_disable(self):
        pass

    def on_destroy(self):
        # Release subscriptions or other temporary state.
        pass
```

Use `start` for references and initial values, `update` for regular
gameplay, and `fixed_update` for physics-related logic. Do not put a
long-running `while True` loop in `update`; use a coroutine instead.

## 5. The objects available to a script

After Play mode starts, `Behaviour` provides:

| Member | Meaning |
|---|---|
| `self.entity` | The Entity carrying this script |
| `self.gameObject` | Compatibility alias for `self.entity` |
| `self.transform` | The entity's Transform component |
| `self.scene` | The current Scene |
| `self.engine` | The running engine |
| `self.input` | Keyboard and mouse helper |
| `self.time` | Runtime time helper |
| `self.audio` | Script-safe audio manager facade |

Use the public API documented in [Engine API reference](engine-api-reference.md).
Avoid reaching into private names beginning with an underscore.

## 6. Transform and movement

```python
from veltrix_engine.math.vector3 import Vector3
from veltrix_engine.scripting.script_base import Behaviour


class Mover(Behaviour):
    speed: float = 4.0

    def update(self, dt):
        direction = Vector3(1, 0, 0)
        self.transform.position += direction * self.speed * dt
```

Transform values are Vector3 objects:

```python
position = self.transform.position
self.transform.position = Vector3(0, 2, 0)
self.transform.rotation.y += 45 * dt
self.transform.scale = Vector3(2, 2, 2)
self.transform.translate(Vector3(0, 1, 0))
```

Always multiply movement and rotation speed by `dt`. Otherwise the object
moves faster on computers that render more frames per second.

## 7. Keyboard and mouse input

```python
from veltrix_engine.input.input_manager import Key, MouseButton
from veltrix_engine.scripting.script_base import Behaviour


class DoorSwitch(Behaviour):
    def update(self, dt):
        if self.input.is_key_just_pressed(Key.E):
            print("Interact once")

        if self.input.is_key_pressed(Key.W):
            print("Held every frame")

        if self.input.is_mouse_button_just_pressed(MouseButton.LEFT):
            print("Clicked once")
```

Use:

- `is_key_pressed` while an action is held.
- `is_key_just_pressed` for a one-time action.
- `is_key_just_released` when a key is released.
- `is_mouse_button_pressed` for a held mouse button.
- `get_mouse_position()` for cursor position.
- `get_mouse_delta()` for mouse movement.
- `get_mouse_scroll_delta()` for the wheel.

Common keys include `Key.W`, `A`, `S`, `D`, `SPACE`, `E`,
`ESCAPE`, `SHIFT`, and `CTRL`. Use the complete enum from
`veltrix_engine.input.input_manager`.

## 8. Components

An entity is useful because components give it capabilities. Retrieve a
component by its class:

```python
from veltrix_engine.rendering.mesh_renderer import MeshRenderer
from veltrix_engine.scripting.script_base import Behaviour


class ColorController(Behaviour):
    def start(self):
        renderer = self.get_component(MeshRenderer)
        if renderer is None:
            print("This entity has no MeshRenderer")
            return
        print("Renderer found")
```

If the component is required, fail early with a clear message:

```python
def start(self):
    renderer = self.require_component(MeshRenderer)
```

Useful methods are `get_component`, `get_component_by_id`,
`require_component`, `add_component`, and `remove_component`.

Never assume a referenced entity exists. Check it:

```python
target = self.find_entity_by_name("Player")
if target is None:
    return
```

## 9. Inspector fields

Public type-annotated class fields are the easiest way to make a script
configurable:

```python
class Enemy(Behaviour):
    speed: float = 2.5
    health: int = 100
    enemy_name: str = "Enemy"
    patrol: bool = True
```

Change these values per entity in the Inspector. Keep defaults simple:
strings, integers, floats, booleans, and supported entity references. Treat
Inspector values as user input and validate values used for division, ranges,
or array indexes.

## 10. A complete player example

```python
from veltrix_engine.input.input_manager import Key
from veltrix_engine.math.vector3 import Vector3
from veltrix_engine.scripting.script_base import Behaviour


class SimplePlayer(Behaviour):
    speed: float = 5.0
    jump_height: float = 2.0

    def update(self, dt):
        direction = Vector3.zero()

        if self.input.is_key_pressed(Key.W):
            direction.z -= 1
        if self.input.is_key_pressed(Key.S):
            direction.z += 1
        if self.input.is_key_pressed(Key.A):
            direction.x -= 1
        if self.input.is_key_pressed(Key.D):
            direction.x += 1

        if direction.magnitude_squared() > 0:
            direction = direction.normalize()

        self.transform.position += direction * self.speed * dt

        if self.input.is_key_just_pressed(Key.SPACE):
            self.transform.position.y += self.jump_height
```

This is a learning example, not a full character controller. For collisions,
gravity, slopes, and reliable jumping, use the physics components and
Character Controller API instead of directly changing position.

## 11. Physics scripts

Physics objects should generally be controlled through their rigid body:

```python
from veltrix_engine.physics.physics_components import RigidBody3DComponent
from veltrix_engine.math.vector3 import Vector3
from veltrix_engine.scripting.script_base import Behaviour


class PushButton(Behaviour):
    force: float = 10.0

    def fixed_update(self, dt):
        body_component = self.get_component(RigidBody3DComponent)
        if body_component is None:
            return
        body = body_component.body
        body.apply_force(Vector3(0, 0, self.force))
```

The exact body and collider fields depend on the selected physics component.
Check the component Inspector and [Engine API reference](engine-api-reference.md).
Do not mix a dynamic rigid body with direct Transform movement every frame.

## 12. Finding, spawning, and destroying

```python
class Spawner(Behaviour):
    def update(self, dt):
        target = self.find_entity_by_name("Player")
        if target is not None:
            distance = self.transform.position.distance_to(
                target.get_component("Transform").position
            )

    def spawn(self, template):
        new_entity = self.instantiate(template, position=self.transform.position)
        if new_entity is None:
            print("Spawn failed")

    def remove_self(self):
        self.destroy()
```

`instantiate` can receive a prefab/template or an entity, depending on the
scene setup. Always check its return value. `destroy()` removes the current
entity; pass another entity to remove a target.

## 13. Coroutines and delayed work

A coroutine is a generator that pauses without blocking the engine:

```python
from veltrix_engine.scripting.script_base import Behaviour, WaitForSeconds


class TemporaryMessage(Behaviour):
    def start(self):
        self.message_routine = self.start_coroutine(self.hide_later())

    def hide_later(self):
        print("Shown")
        yield WaitForSeconds(2.0)
        print("Hidden")
```

Available waits:

```python
yield WaitForSeconds(1.5)
yield WaitForFrames(3)
yield WaitUntil(lambda: self.health <= 0)
yield None
```

`None` waits one frame. Stop a routine with its returned handle:

```python
self.stop_coroutine(self.message_routine)
self.stop_all_coroutines()
```

Use `invoke("method_name", delay)` for one delayed call and
`invoke_repeating("method_name", delay, repeat_rate)` for repeated calls.

## 14. Events and messages

Events let scripts communicate without importing one another:

```python
class Switch(Behaviour):
    def press(self):
        self.emit_event("switch_pressed", self.entity.name)


class Door(Behaviour):
    def start(self):
        self.unsubscribe = self.on_event("switch_pressed", self.open)

    def open(self, switch_name):
        print("Opened by", switch_name)

    def on_destroy(self):
        if hasattr(self, "unsubscribe"):
            self.unsubscribe()
```

For direct communication, use `send_message(target, method_name, *args)`.
For the current entity and its children, use `broadcast_message`.

## 15. Audio and user settings

The script-safe audio facade is available as `self.audio`:

```python
class SoundButton(Behaviour):
    def press(self):
        if self.audio is not None:
            self.audio.play_sound("assets/click.wav", volume=1.0)
```

For project settings:

```python
music_volume = self.get_user_setting("music_volume", 1.0)
self.set_user_setting("music_volume", 0.5)
self.save_user_settings()
```

Audio paths must be project-relative and the file must be available to the EXE.

## 16. Debugging scripts

Start with the smallest test:

```python
class DebugScript(Behaviour):
    def start(self):
        print("Loaded", self.entity.name)

    def update(self, dt):
        if self.transform is None:
            print("Transform missing")
            return
```

Then check:

1. Is the correct script selected in the Python Script component?
2. Is the entity enabled?
3. Are you in Play mode?
4. Does the class inherit from `Behaviour`?
5. Is the file saved?
6. Does the entity have every required component?
7. Is the asset path project-relative?
8. What is the last line of the error message?

Common errors:

- **ImportError**: an import path or class name is wrong.
- **AttributeError**: an object is missing or a member name is wrong.
- **TypeError**: a method received the wrong kind of value.
- **NoneType error**: a lookup returned `None`; add a check.
- **No visible movement**: check Transform, Play mode, camera, scale, and
  whether another system is controlling the same object.

## 17. Performance and clean code

- Do not print every frame in a finished script.
- Cache component references in `start` when used often.
- Prefer events over repeatedly searching the whole scene.
- Use `fixed_update` for physics work.
- Split large scripts into focused scripts.
- Use meaningful names such as `player_controller.py`.
- Keep gameplay scripts in the project, not in the engine installation.
- Test one feature at a time and save the scene frequently.

## 18. Next references

- [Engine API reference](engine-api-reference.md) for components and services.
- [Scripting reference](scripting-reference.md) for the complete Behaviour API.
- [Script presets](script-presets.md) for ready-made camera and object scripts.
- [Troubleshooting](troubleshooting.md) when the EXE cannot load a script.

