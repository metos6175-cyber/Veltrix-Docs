# Script Presets

This guide lists ready-made scripts that come with Veltrix Engine. You can use these directly in your projects without writing code from scratch!

---

## 🎯 What Are Presets?

**Presets** are pre-written scripts that handle common gameplay tasks. Instead of writing code yourself, you can just attach a preset and adjust its parameters in the Inspector.

**Where to find them:**
- Engine workspace: `scripts/presets/`
- Your project: `presets/` (copied automatically)

**How to use:**
1. Select an entity in the Hierarchy
2. Add PythonScript component
3. Set script path to the preset (e.g., `presets/camera/camera_free_fly.py`)
4. Adjust parameters in Inspector
5. Press Play to test

---

## 📷 Camera Presets

### Free Fly Camera
**File:** `presets/camera/camera_free_fly.py`

**What it does:** A free-roaming camera you can control with keyboard and mouse. Great for debugging or flying around your scene.

**Controls:**
- **WASD** - Move forward/back/left/right
- **Q/E** - Move up/down
- **Shift** - Sprint (move faster)
- **Right-click + drag** - Look around

**Useful Parameters:**
- `move_speed` - How fast the camera moves (default: 5.0)
- `sprint_multiplier` - Speed multiplier when sprinting (default: 2.0)
- `mouse_sensitivity` - How fast mouse look responds (default: 0.1)
- `require_right_mouse_for_look` - If true, must hold right-click to look (default: true)

**Best for:**
- Debugging and testing scenes
- Flying around to check level design
- First-person camera prototype

---

### Follow Camera
**File:** `presets/camera/camera_follow.py`

**What it does:** Camera smoothly follows a target entity (like the player). Great for third-person games.

**Useful Parameters:**
- `target` - The entity to follow (drag entity here)
- `target_name` - Alternative: specify target by name (string)
- `offset_x/y/z` - Camera offset from target (default: 0, 5, -10)
- `follow_x/y/z` - Which axes to follow (default: all true)
- `position_smooth` - How smoothly camera moves (0 = instant, 1 = very smooth)
- `rotation_smooth` - How smoothly camera rotates (0 = instant, 1 = very smooth)

**Best for:**
- Third-person character games
- Following the player
- Smooth camera tracking

**Example Setup:**
1. Create a player entity
2. Create a camera entity
3. Attach this preset to camera
4. Set target to your player entity
5. Adjust offset to get the right view

---

### Orbit Camera
**File:** `presets/camera/camera_orbit.py`

**What it does:** Camera orbits around a target when you drag the mouse. Great for showcasing objects or isometric views.

**Controls:**
- **Left-click + drag** - Rotate around target
- **Scroll wheel** - Zoom in/out

**Useful Parameters:**
- `target` - The entity to orbit around
- `target_name` - Alternative: specify target by name
- `pivot_offset_x/y/z` - Offset from target center
- `distance` - Initial distance from target (default: 10.0)
- `min_distance` - How close you can zoom (default: 2.0)
- `max_distance` - How far you can zoom (default: 50.0)
- `require_right_mouse` - If true, use right-click instead of left-click

**Best for:**
- Showcasing 3D models
- Isometric game views
- Product viewers
- Architectural walkthroughs

---

## 🎮 Object Presets

### Spin Object
**File:** `presets/object/object_spin.py`

**What it does:** Makes an object rotate continuously. Great for pickups, collectibles, or decorative objects.

**Useful Parameters:**
- `speed_x` - Rotation speed around X axis (degrees per second)
- `speed_y` - Rotation speed around Y axis (default: 90.0)
- `speed_z` - Rotation speed around Z axis
- `local_space` - If true, rotates around local axes (object's own axes)

**Best for:**
- Spinning collectibles (coins, gems)
- Rotating decorations
- Animated props
- UI elements

**Example:** Set `speed_y = 90` for a spinning coin effect.

---

### Ping-Pong Object
**File:** `presets/object/object_ping_pong.py`

**What it does:** Moves an object back and forth between two points. Great for moving platforms, doors, or patrolling enemies.

**Useful Parameters:**
- `offset_x/y/z` - How far to move from start position
- `speed` - Movement speed (default: 2.0)
- `pause_time` - How long to pause at each end (default: 0.0)
- `smooth_motion` - If true, uses smooth easing (default: true)

**Best for:**
- Moving platforms
- Sliding doors
- Patrolling enemies
- Animated decorations

**Example:** Set `offset_y = 5` for a platform that moves up and down.

---

### Look At Object
**File:** `presets/object/object_look_at.py`

**What it does:** Makes an object always face toward another entity. Great for turrets, security cameras, or billboards.

**Useful Parameters:**
- `target` - The entity to look at
- `target_name` - Alternative: specify target by name
- `yaw_only` - If true, only rotates horizontally (Y axis)
- `rotation_smooth` - How smoothly it rotates (0 = instant, 1 = very smooth)

**Best for:**
- Security cameras
- Turrets that track the player
- Billboards that always face the camera
- Spotlights that follow targets

**Example:** Attach to a spotlight and set target to player for a tracking light.

---

### Hover Object
**File:** `presets/object/object_hover.py`

**What it does:** Makes an object float up and down gently. Can also add spin. Great for floating pickups, power-ups, or magical effects.

**Useful Parameters:**
- `axis_x/y/z` - Which axis to float along (default: Y axis)
- `amplitude` - How far it floats (default: 0.5)
- `frequency` - How fast it floats (default: 2.0)
- `spin_x/y/z` - Optional rotation speeds

**Best for:**
- Floating power-ups
- Magical items
- Ghosts or spirits
- Sci-fi floating objects

**Example:** Set `amplitude = 0.3, frequency = 1.5` for gentle floating.

---

### Proximity Door
**File:** `presets/object/object_proximity_door.py`

**What it does:** A sliding door that opens when the player (or target) gets close. Great for automatic doors, gates, or secret passages.

**Useful Parameters:**
- `target` - The entity that triggers the door (usually player)
- `target_name` - Alternative: specify target by name
- `open_distance` - How close target must be to open (default: 3.0)
- `close_distance` - How far target must be to close (default: 5.0)
- `slide_x/y/z` - Which direction to slide (default: X axis)
- `open_speed` - How fast the door opens (default: 2.0)

**Best for:**
- Automatic doors
- Secret passages
- Gates
- Barriers

**Example:** Set `slide_x = 2` for a door that slides 2 units to the right.

---

## 🔧 Utility Presets

### Transform Clamp
**File:** `presets/general/transform_clamp.py`

**What it does:** Limits an object's position and/or rotation to stay within bounds. Great for keeping players in a level or preventing objects from going off-screen.

**Useful Parameters:**
- `limit_x/y/z` - If true, limit that axis
- `min_x/y/z` - Minimum allowed position
- `max_x/y/z` - Maximum allowed position
- `limit_pitch/yaw/roll` - If true, limit rotation
- `min_pitch/yaw/roll` - Minimum rotation
- `max_pitch/yaw/roll` - Maximum rotation

**Best for:**
- Keeping player in level bounds
- Preventing camera from going underground
- Limiting object rotation
- Constraining UI elements

**Example:** Set `limit_y = true, min_y = 0` to prevent player from falling through floor.

---

## 🎨 Combining Presets

You can attach multiple presets to one entity for combined effects!

### Good Combinations:

**Free Camera + Transform Clamp**
- Result: Free camera that cannot leave the playable area
- Use for: Debugging with boundaries

**Follow Camera + Transform Clamp**
- Result: Camera follows player but stays in arena
- Use for: Boss fights, confined spaces

**Proximity Door + Look At**
- Result: Door that opens and rotates toward player
- Use for: Smart doors, interactive elements

**Hover + Spin**
- Result: Object that floats and rotates
- Use for: Special collectibles, magical items

**Ping-Pong + Look At**
- Result: Platform that moves and faces player
- Use for: Dynamic level elements

---

## 💡 Tips for Using Presets

### 1. Start with Defaults
First try the preset with default parameters. Press Play and see what it does. Then adjust parameters to fit your needs.

### 2. Use Inspector for Tweaking
All preset parameters appear in the Inspector. You can adjust them without editing the script file.

### 3. Combine with Custom Scripts
Presets handle common tasks. Add your own custom script for game-specific logic on top of presets.

### 4. Learn from Presets
Open preset files to see how they work. They're great examples of well-written Veltrix scripts!

### 5. Modify Presets
If a preset almost does what you want, copy it to your project and modify it. Rename it to avoid confusion.

---

## 🚀 Quick Start Examples

### Make a Spinning Coin
1. Create a cylinder entity (coin)
2. Attach `object_spin.py`
3. Set `speed_y = 180` (spins faster)
4. Press Play

### Make a Floating Power-Up
1. Create a sphere entity (power-up)
2. Attach `object_hover.py`
3. Set `amplitude = 0.2, frequency = 2.0`
4. Attach `object_spin.py`
5. Set `speed_y = 90`
6. Press Play

### Make an Automatic Door
1. Create a box entity (door)
2. Attach `object_proximity_door.py`
3. Set `target` to your player entity
4. Set `slide_x = 2` (slides right)
5. Press Play and walk toward door

### Make a Camera Follow Player
1. Create a camera entity
2. Attach `camera_follow.py`
3. Set `target` to your player entity
4. Set `offset_y = 5, offset_z = -10`
5. Press Play

---

## 📚 Next Steps

- **Read scripting guide** (`docs/scripting.md`) to write your own scripts
- **Check API reference** (`docs/script-api-reference.md`) for all available methods
- **Experiment** with combining presets in different ways
- **Modify presets** to learn how they work

---

**Happy Game Making!** 🎮✨
