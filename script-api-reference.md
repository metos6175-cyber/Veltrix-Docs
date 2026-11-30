# Script API Reference

Quick reference for common scripting tasks and methods.

---

## 🔄 Script Lifecycle Hooks

These are the special functions that scripts can implement:

```python
# Function-based scripts
def start(entity):
    """Called once when the script starts."""
    pass

def fixed_update(entity, dt):
    """Called at fixed time intervals (good for physics)."""
    pass

def update(entity, dt):
    """Called every frame (main game loop)."""
    pass

def late_update(entity, dt):
    """Called after all update() functions."""
    pass

def on_destroy(entity):
    """Called when the entity is destroyed."""
    pass
```

```python
# Class-based scripts (recommended)
class Script:
    def start(self, entity):
        """Called once when the script starts."""
        pass

    def fixed_update(self, entity, dt):
        """Called at fixed time intervals (good for physics)."""
        pass

    def update(self, entity, dt):
        """Called every frame (main game loop)."""
        pass

    def late_update(self, entity, dt):
        """Called after all update() functions."""
        pass

    def on_destroy(self, entity):
        """Called when the entity is destroyed."""
        pass
```

**Parameters:**
- `entity` - The entity this script is attached to
- `dt` - Delta time (time since last frame, in seconds)

---

## 🎮 Entity Methods

Common entity operations:

```python
# Properties
entity.name              # String name of the entity
entity.enabled           # Boolean (is entity active?)
entity.scene             # The scene this entity belongs to

# Component access
entity.get_component(Transform)              # Get component (returns None if missing)
entity.has_component(Transform)              # Check if entity has component
entity.add_component(component)             # Add a component
entity.remove_component(Transform)          # Remove a component
entity.get_components()                      # Get all components

# Transform shortcuts
entity.get_world_position()                 # Get world position as Vector3
entity.set_world_position(Vector3(x,y,z))   # Set world position

# Lifecycle
entity.destroy()                             # Remove entity from scene
```

**Important Notes:**
- Every entity automatically has a `Transform` component
- `get_component()` returns `None` if component is missing (always check!)
- `destroy()` removes the entity from the scene

---

## 🌍 Scene Methods

Scene-level operations:

```python
# Finding entities
scene.get_entity_by_name("Player")                    # Get entity by exact name
scene.get_entities_by_name("Enemy")                   # Get all entities with name
scene.find_entities_with_component(SomeComponent)     # Get all with component

# Entity management
scene.add_entity(entity)                              # Add entity to scene
scene.remove_entity(entity)                           # Remove entity from scene

# Data storage (persistent across scenes)
scene.set_data("player_score", 100)                    # Store data
scene.get_data("player_score", default=0)              # Retrieve data
```

**Tips:**
- Use `get_entity_by_name()` only when entity names are stable (don't change them!)
- Scene data is useful for passing information between scripts

---

## ⚙️ Engine Methods

Engine-level operations:

```python
# Access engine from entity
engine = entity.scene.engine

# Scene management
engine.current_scene                                  # Currently active scene
engine.load_scene_json("scene/NextScene.Scene", set_current=True)  # Load JSON scene data

# Managers
engine.input_manager                                   # Input handling
engine.audio_manager                                   # Audio playback
engine.physics_manager                                 # Physics simulation
engine.resource_manager                               # Asset loading
```

---

## 🎨 Graphics Settings

Control graphics quality at runtime:

```python
# Get current settings
engine.get_graphics_settings()                         # Dict of all settings
engine.get_quality_profile()                           # "low", "medium", or "high"
engine.get_shadow_quality()                            # "off", "low", "medium", "high"

# Change settings
engine.set_quality_profile("low")                      # Broad quality switch
engine.set_graphics_quality("medium")                   # Set overall quality
engine.set_shadow_quality("high")                       # Set shadow quality only
```

**Use Cases:**
- Settings menu in your game
- Performance optimization options
- Toggle shadows for performance

---

## ⌨️ Input Methods

Handle keyboard and mouse input:

```python
# Get input manager
input_manager = entity.scene.engine.input_manager

# Keyboard checks
input_manager.is_key_pressed(Key.W)                    # Key is currently held down
input_manager.is_key_just_pressed(Key.SPACE)          # Key was pressed this frame
input_manager.is_key_just_released(Key.E)              # Key was released this frame

# Mouse button checks
input_manager.is_mouse_button_pressed(MouseButton.LEFT)     # Button held down
input_manager.is_mouse_button_just_pressed(MouseButton.RIGHT) # Button pressed this frame

# Mouse position
input_manager.get_mouse_position()                      # (x, y) tuple
input_manager.get_mouse_delta()                        # Movement since last frame
input_manager.get_mouse_scroll_delta()                 # Scroll wheel delta
```

**Import keys:**
```python
from veltrix_engine.input.input_manager import Key, MouseButton
```

**Common Keys:**
- `Key.W, Key.A, Key.S, Key.D` - Movement
- `Key.SPACE` - Jump/action
- `Key.ESCAPE` - Menu/exit
- `Key.SHIFT, Key.CTRL, Key.ALT` - Modifiers

**Mouse Buttons:**
- `MouseButton.LEFT` - Primary click
- `MouseButton.RIGHT` - Secondary click
- `MouseButton.MIDDLE` - Middle click/scroll

---

## 📍 Transform Methods

Position, rotation, and scale:

```python
# Get transform
transform = entity.get_component(Transform)

# Position (Vector3)
transform.position.x += 1.0 * dt                      # Move along X
transform.position = Vector3(0, 5, -10)               # Set position

# Rotation (Vector3, in degrees)
transform.rotation.y += 90.0 * dt                      # Rotate around Y
transform.rotation = Vector3(0, 45, 0)                # Set rotation

# Scale (Vector3)
transform.scale.x = 2.0                               # Scale on X
transform.scale = Vector3(1, 1, 1)                    # Set scale

# Helper methods
transform.translate(Vector3(1, 0, 0))                  # Move by offset
transform.look_at(target_position)                    # Face toward position
transform.get_world_position()                         # Get world position
transform.set_world_position(Vector3(0, 5, 0))        # Set world position
```

**Import:**
```python
from veltrix_engine.core.transform import Transform
```

---

## 🔢 Vector3 Methods

3D math operations:

```python
# Create vectors
Vector3.zero()                                        # (0, 0, 0)
Vector3(1.0, 2.0, 3.0)                               # Custom values
Vector3.forward()                                     # (0, 0, -1)
Vector3.up()                                          # (0, 1, 0)
Vector3.right()                                       # (1, 0, 0)

# Operations
v.normalize()                                         # Make length = 1
v.magnitude()                                         # Get length
v.magnitude_squared()                                 # Get length squared (faster)
v.distance_to(other)                                  # Distance to another vector
v.lerp(other, alpha)                                  # Linear interpolation
v.dot(other)                                          # Dot product
v.cross(other)                                        # Cross product

# Arithmetic
v + other                                             # Add vectors
v - other                                             # Subtract vectors
v * 2.0                                               # Multiply by scalar
v / 2.0                                               # Divide by scalar
```

**Import:**
```python
from veltrix_engine.math.vector3 import Vector3
```

---

## 🏏 Physics Methods

3D rigid body physics:

```python
# Get rigid body component
rb_comp = entity.get_component(RigidBody3DComponent)

if rb_comp:
    body = rb_comp.body
    
    # Velocity
    body.linear_velocity = Vector3(5, 0, 0)            # Set velocity
    body.angular_velocity = Vector3(0, 90, 0)         # Set rotation speed
    
    # Forces and impulses
    body.apply_force(Vector3(0, 100, 0))               # Apply continuous force
    body.apply_impulse(Vector3(0, 500, 0))             # Apply instant impulse
    
    # Properties
    body.mass = 10.0                                   # Set mass
    body.friction = 0.5                                # Set friction
```

**Import:**
```python
from veltrix_engine.physics.physics_3d import RigidBody3DComponent
```

---

## 🔊 Audio Methods

Play sounds and music:

```python
# Get audio manager
audio_manager = entity.scene.engine.audio_manager

# Sound effects (one-shot)
audio_manager.play_sound("jump.wav", volume=1.0)      # Play once
audio_manager.play_sound("explosion.wav", volume=0.8)

# Music (looping)
audio_manager.play_music("theme.ogg", loop=True, volume=0.7)

# Volume controls
audio_manager.set_master_volume(0.9)                   # Overall volume (0-1)
audio_manager.set_music_volume(0.6)                    # Music volume
audio_manager.set_sfx_volume(1.0)                      # Sound effects volume
```

---

## 🎨 Material Methods

Change how objects look:

```python
# Get mesh renderer
mesh_renderer = entity.get_component(MeshRenderer)

if mesh_renderer and mesh_renderer.material:
    material = mesh_renderer.material
    
    # Color (RGBA, 0-1)
    material.diffuse_color = (1, 0, 0, 1)             # Red
    material.diffuse_color = (1, 1, 1, 0.5)           # 50% transparent
    
    # Transparency
    material.transparent = True                        # Enable transparency
    material.depth_write = False                        # Disable depth write
    
    # Blend mode
    material.blend_mode = "alpha"                       # Normal transparency
    material.blend_mode = "additive"                    # Glow effect
    material.blend_mode = "multiply"                    # Darken effect

    # Ambient occlusion texture (AO map red channel; affects ambient lighting)
    material.set_ao_texture("textures/prop_ao.png")
    material.set_ao_strength(0.7)                        # 0 = off, 1 = full map
```

glTF `occlusionTexture` maps backed by external image URIs and Wavefront MTL
`map_ao` maps are loaded automatically. Materials without an AO map skip the
shader texture sample.

The glTF/GLB importer supports external, data-URI, and GLB-embedded buffers,
interleaved attributes, sparse accessors, mesh vertex colors, and skinned meshes using
`JOINTS_0`, `WEIGHTS_0`, inverse bind matrices, and animation channels for
translation, rotation, and scale. Imported bone parents are resolved through
non-joint helper nodes. External `.gltf` buffer files (commonly `.bin`) must be
present beside the model at the URI declared in the file; missing or truncated
buffers and out-of-range accessors are reported with the referenced buffer or
accessor rather than being read as empty data. A static mesh without skin and
joint attributes does not contain a rig for the engine to animate.

The scene-wide AO toggle and strength are available in the Light section of
the editor Inspector and can also be set from a script:

```python
entity.scene.set_ambient_occlusion(enabled=True, strength=0.75)
```

---

## 📦 Inspector Variables

Expose variables to the editor Inspector:

```python
class Script:
    def __init__(self):
        # These appear in Inspector and can be edited there
        self.speed = 5.0          # float
        self.health = 100         # int
        self.name = "Player"      # str
        self.is_active = True     # bool
        self.target = None        # entity (by name)
```

**Supported Types:**
- `str` - Text string
- `int` - Integer number
- `float` - Decimal number
- `bool` - True/False checkbox
- `entity` - Reference to another entity (by name)

**Behavior:**
- Class-based scripts: values on `self`
- Function-basedcripts: values as globals
- Entity references resolve by name to runtime entity or `None`

---

## 🛡️ Safe Guard Pattern

Always check for None to prevent crashes:

```python
# Good pattern - check dependencies
scene = entity.scene
engine = scene.engine if scene else None
transform = entity.get_component(Transform)

if engine is None or transform is None:
    return  # Can't run without these

# Now safe to use
input_manager = engine.input_manager
transform.position.x += 1.0
```

**Why this matters:**
- Prevents crashes when components are missing
- Makes scripts more robust
- Easier to debug when something is missing

---

## 📚 Additional Resources

- **Getting Started:** `docs/getting-started.md` - Learn the basics
- **Scripting Guide:** `docs/scripting.md` - Complete scripting tutorial
- **JVScript reusable systems:** `docs/jvscript-systems.md` - Events, modules, UI and entity operations
- **Script Presets:** `docs/script-presets.md` - Ready-made scripts
- **Troubleshooting:** `docs/troubleshooting.md` - Fix common problems

---

**Quick Reference Summary:**

| Task | Method |
|------|--------|
| Get component | `entity.get_component(Type)` |
| Find entity | `scene.get_entity_by_name("Name")` |
| Check input | `input_manager.is_key_pressed(Key.W)` |
| Move object | `transform.position += direction * dt` |
| Rotate object | `transform.rotation.y += speed * dt` |
| Apply force | `body.apply_force(force_vector)` |
| Play sound | `audio_manager.play_sound("file.wav")` |
| Change color | `material.diffuse_color = (r, g, b, a)` |

---

**Happy Coding!** 🎮✨
# Script API reference (legacy detailed page)

For the maintained beginner-to-advanced reference, start with
[scripting-reference.md](scripting-reference.md). This page remains as the
older detailed lookup and examples; when it disagrees with the current source
code, the maintained reference and `veltrix_engine/scripting/script_base.py`
are authoritative.
