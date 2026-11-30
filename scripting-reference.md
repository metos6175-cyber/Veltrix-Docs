# Scripting reference

## Imports

```python
from veltrix_engine.scripting.script_base import (
    Behaviour, WaitForSeconds, WaitForFrames, WaitUntil,
)
```

## Time

`dt` is the current frame duration in seconds. Use `speed * dt`, never `speed` alone, for frame-rate-independent movement.

## Inspector fields

Type-annotated class attributes become editable fields:

```python
class Settings(Behaviour):
    speed: float = 5.0
    lives: int = 3
    display_name: str = "Player"
    invulnerable: bool = False
```

Keep defaults simple and serializable. Validate inspector values before using them.

## Communication

Use `send_message(target, "method_name", value)` for loose coupling. Use `on_event` and `emit_event` for broadcast-style game events.

## User settings

Scripts can call `get_user_setting(key, default)`, `set_user_setting(key, value)`, `update_user_settings(values)`, and `save_user_settings()`.

## Compatibility

The older function-style adapter remains for compatibility, but new code should inherit from `Behaviour`. Its implementation is in `veltrix_engine/scripting/behaviour/base.py`; `script_base.py` remains a compatibility export.
