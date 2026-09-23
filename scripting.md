# Python scripting for beginners

## The basic script

```python
from veltrix_engine.scripting.script_base import Behaviour


class HelloPlayer(Behaviour):
    def start(self):
        print("The game started")

    def update(self, dt):
        pass
```

A class creates a script type. `start` runs once and `update` runs every frame. Indentation is part of Python syntax; use four spaces.

## Python concepts

```python
speed = 4.0

if speed > 0:
    print("moving")

def add(a, b):
    return a + b
```

A `None` value means an object is missing. Check it before using it.

## Keyboard movement

```python
from veltrix_engine.input.input_manager import Key
from veltrix_engine.math.vector3 import Vector3
from veltrix_engine.scripting.script_base import Behaviour


class Player(Behaviour):
    speed: float = 5.0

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
        self.transform.position += direction * self.speed * dt
```

The engine provides `self.entity`, `self.transform`, `self.input`, `self.time`, `self.engine`, and `self.audio`.

## Lifecycle

Use `start()` for setup, `update(dt)` for normal gameplay, `fixed_update(dt)` for fixed-step physics work, `late_update(dt)` after regular updates, and `on_destroy()` for cleanup.

## Components

```python
from veltrix_engine.rendering.mesh_renderer import MeshRenderer

def start(self):
    renderer = self.require_component(MeshRenderer)
```

Use `get_component(Type)` when a component is optional and `require_component(Type)` when it is required.

## Coroutines and events

```python
from veltrix_engine.scripting.script_base import Behaviour, WaitForSeconds

class Door(Behaviour):
    def start(self):
        self.start_coroutine(self.open_later())

    def open_later(self):
        yield WaitForSeconds(2.0)
        self.emit_event("door_opened", self.entity.name)
```

Other waits are `WaitForFrames(n)` and `WaitUntil(predicate)`. Store the returned handle if you may call `stop_coroutine(handle)`.

## Good habits

- Use `dt` for movement and timers.
- Check optional components and targets for `None`.
- Keep one responsibility per script.
- Read the bottom line of a traceback first; it usually names the failing line.

