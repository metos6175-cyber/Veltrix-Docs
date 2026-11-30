# JVScript: Complete Veltrix Engine Scripting Manual

This manual explains the complete built-in JVScript system: creating and
attaching scripts, syntax, variables, lifecycle, expressions, actions, reusable
modules, events, UI, audio, physics, multiplayer and debugging.

JVScript is a JSON-like data language for game logic. The engine validates a
file, compiles it into internal instructions and runs only explicitly allowed
operations. A JVScript file is not Python and cannot execute arbitrary source
code. You can build gameplay using JVScript alone; legacy Python scripts remain
supported for compatibility.

## 1. Files and your first run

JVScript files use either **.jvs** (the recommended short extension) or
**.jvscript**. Both extensions use the same language. Store scripts in a project
folder such as **Assets/Scripts/** or **scripts/**.

In the editor, open a scene, select an entity, add the **JVScript** component,
select a script in the Inspector, save the scene and press Play. You can attach
multiple files to an entity; lifecycle actions run in the order shown in the
Inspector.

### A beginner workflow, step by step

1. Create or open a Veltrix project and save a scene.
2. In the project asset browser, create **Assets/Scripts/** if it does not exist.
3. Create a text file named **first_script.jvs**. Make sure your editor did not
   append **.txt** to the filename.
4. Paste the example below and save the file.
5. In the scene Hierarchy, select an entity with a Transform. An empty entity is
   sufficient for the movement example.
6. In the Inspector, add the **JVScript** component and choose **first_script.jvs**.
7. Save the scene, press Play and use WASD. Focus the game viewport if keyboard
   input does not reach the game.
8. Stop Play mode before changing the scene or script setup.

The project keeps source scripts as assets. A scene stores which entities have
the JVScript component and which script files it references. The scene and the
script are separate files, so a reusable script can be attached to many
entities.

Create **Assets/Scripts/player.jvs**:

~~~json
{
  "version": 1,
  "variables": {"speed": 5.0},
  "update": [
    {
      "op": "translate",
      "vector": [
        {"multiply": [{"input_axis": ["A", "D"]}, "$speed", "$dt"]},
        0,
        {"multiply": [{"input_axis": ["S", "W"]}, "$speed", "$dt"]}
      ]
    }
  ]
}
~~~

Attach it to an entity with a Transform. Movement is multiplied by delta time,
so it does not depend on rendering speed. You can validate a script in the
editor before entering Play mode.

### What the first script does

- **version** tells the loader which JVScript file format to read.
- **variables.speed** stores a starting speed value that you can adjust.
- **update** contains actions run repeatedly while the game is running.
- **op: translate** moves the entity that owns this script.
- **input_axis** returns -1, 0 or 1 depending on which key is held.
- **multiply** combines the input, speed and elapsed frame time.
- **vector** provides the movement amount on the x, y and z axes.

Actions are data objects. Their **op** value selects the operation; the other
fields are parameters for that operation. Arrays such as **then** and
**update** contain actions in execution order. Indentation is only for human
readability; JSON braces, brackets, quotes and commas define the structure.

### A small interaction exercise

Create an entity named **Door** and disable it in the Inspector. Attach the
following script to another entity. When the player presses E, the script finds
the door by its exact scene name and enables it:

~~~json
{
  "version": 1,
  "variables": {"door": null},
  "start": [
    {"op": "find_entity", "name": "Door", "store": "door"}
  ],
  "update": [
    {"op": "if", "when": {"input_just_pressed": "E"}, "then": [
      {"op": "set_active", "target": "$door", "value": true}
    ]}
  ]
}
~~~

If the door does not appear, check its spelling and make sure it is in the same
loaded scene. **find_entity** searches the current scene, not every scene in the
project.

A JVScript file must be valid UTF-8 JSON. JSON does not allow comments, single
quotes or a trailing comma after the last item. The validator rejects unknown
operations.

## 2. File structure

~~~json
{
  "version": 1,
  "variables": {},
  "functions": {},
  "systems": {},
  "messages": {},
  "events": {},
  "awake": [],
  "start": [],
  "update": [],
  "fixed_update": [],
  "late_update": [],
  "on_enable": [],
  "on_disable": [],
  "on_destroy": [],
  "on_collision_enter": [],
  "on_collision_stay": [],
  "on_collision_exit": [],
  "on_trigger_enter": [],
  "on_trigger_stay": [],
  "on_trigger_exit": []
}
~~~

Every field except **version** is optional.

| Root key | Purpose |
|---|---|
| **version** | Format version; currently 1. |
| **variables** | Default variables and state for this script instance. |
| **functions** | Local named functions. |
| **systems** | User-defined reusable action blocks composed from JVScript operations. |
| **messages** | Handlers for messages sent between entities. |
| **events** | Handlers for named scene events. |
| **awake** | One-time setup before **start**. |
| **start** | One-time initialization. |
| **update** | Regular gameplay logic. |
| **fixed_update** | Logic in the fixed physics step. |
| **late_update** | Logic after the regular update. |
| **on_enable/on_disable** | Called when the script's entity or component is enabled or disabled. |
| **on_destroy** | Cleanup when the script/entity is destroyed. |
| **on_collision_enter/stay/exit** | Beginning, continuation and end of a physical collision. |
| **on_trigger_enter/stay/exit** | Entry, stay and exit for a trigger. |

Supported values are standard JSON values: null, boolean, number, string,
array and object. 3D vectors are arrays **[x, y, z]**; 2D physics vectors use
**[x, y]**.

## 3. Variables, paths and context

### Script state

Initial variables go in **variables**:

~~~json
{
  "variables": {
    "health": 100,
    "score": 0,
    "can_jump": true,
    "target": null,
    "inventory": [],
    "settings": {"music": 0.8}
  }
}
~~~

Reference a variable with a dollar sign, for example **$health**. Change it
with **set_variable**. Every attached script instance has its own variables.
Function parameters and loop-local values take precedence over a global
variable with the same name.

~~~json
{"op": "set_variable", "name": "health", "value": {"subtract": ["$health", 10]}}
~~~

### Nested values

Use a dotted path to read a nested object field, for example
**$event.player.name**. Use the **index** expression for a dynamic array index
or object key:

~~~json
[
  {"index": ["$inventory", 0]},
  {"index": ["$scores", "$player_id", 0]}
]
~~~

For an object, the second argument is the key and the third optional argument
is the fallback value. For an array, the second argument is the index and the
third value is returned if the index is invalid.

### Context values

| Variable | Meaning |
|---|---|
| **$entity** | Entity running the script or handler. |
| **$other** | Other entity in a collision/trigger hook. |
| **$dt**, **$delta_time** | Duration of the current step in seconds. |
| **$time** | Runtime elapsed time for this script instance. |
| **$frame** | Number of updates for this script instance. |
| **$arg0**, **$arg1**… | Function or message handler arguments. |
| **$args** | Message handler arguments as an array. |
| **$event**, **$payload** | Data for the current named event. |
| **$event_name** | Name of the event currently being handled. |
| **$sender** | Entity that emitted the event. |
| **$network_event** | Event read by the network_poll action. |

The one-time **start** and **on_destroy** hooks guarantee **$entity**. Update
hooks also receive delta time and the frame count. Event handlers receive their
own entity and the event data.

## 4. Lifecycle, messages and events

Lifecycle hooks define when the engine runs a block. **awake** runs once
before **start**. **on_enable** and **on_disable** run when the owning entity
or script component changes enabled state. Collision hooks require the
appropriate colliders/bodies and trigger settings in the scene.

### Messages between entities

**send_message** calls a named handler on a target entity:

~~~json
{"op": "send_message", "target": "$player", "message": "take_damage", "args": [15]}
~~~

Define the target handler under **messages**. Arguments are available as
**$arg0**, **$arg1** and **$args**:

~~~json
{
  "messages": {
    "take_damage": [
      {"op": "set_variable", "name": "health", "value": {"max": [0, {"subtract": ["$health", "$arg0"]}]}},
      {"op": "if", "when": {"equals": ["$health", 0]}, "then": [{"op": "event_emit", "event": "player.died"}]}
    ]
  }
}
~~~

Messages are delivered to scripts loaded on the target entity. A JVScript
message handler runs in the target entity's context. A message calls a
specific target; an event is broadcast to subscribers in the scene.

Use **broadcast_message** to call the same named handler on the script's
entity and its direct children:

~~~json
{"op": "broadcast_message", "message": "round_started", "args": [3]}
~~~

### Runtime components

JVScript can add and remove components that are already registered with the
engine. **settings** is the component's serialized property object; the
component name can be its registered name, class name, or component ID.

~~~json
[
  {"op": "add_component", "target": "$entity", "component": "Camera", "settings": {"is_main": true}},
  {"op": "remove_component", "target": "$entity", "component": "Camera"}
]
~~~

### Custom events and signals

A script can declare handlers under **events**. The **event_emit** action
sends an event to all registered JVScript handlers in the active scene.
Choose project-specific names; a useful convention is a dotted category such
as **inventory.item_added**, **health.changed** or **quest.completed**.

~~~json
{
  "events": {
    "inventory.item_added": [
      {"op": "set_variable", "name": "last_item", "value": "$event.item"},
      {"op": "log", "message": {"concat": ["Added: ", "$event.item"]}}
    ]
  },
  "messages": {
    "add_item": [
      {"op": "event_emit", "event": "inventory.item_added", "data": {"item": "$arg0"}}
    ]
  }
}
~~~

Events are synchronous and local to a scene; they are not network messages.
Nested event dispatch is limited to a depth of 32 to prevent cyclic events
from blocking the runtime.

UI components emit these events automatically:

- **ui.click** on a button click; data includes **entity**, **text** and **action**;
- **ui.change** on a dropdown change; data includes **entity**, **value** and **index**;
- **ui.change** on a text input change; data includes **entity** and **value**.

An **events.ui.click** handler can centrally process menu buttons.

## 5. Expressions

An expression is a JSON object with one key, for example
**{"greater": ["$health", 0]}**. Expressions can be nested and used wherever
an action expects a value.

### Math

| Expression | Meaning |
|---|---|
| **add** | Adds all operands. |
| **subtract** | First operand minus the sum of the rest. |
| **multiply** | Multiplies all operands. |
| **divide** | Divides in order; division by zero raises a script error. |
| **mod** | Remainder of two numbers. |
| **min**, **max** | Smallest or largest operand. |
| **abs**, **floor**, **ceil**, **round**, **negate** | Absolute value, rounding and sign change. |
| **sqrt**, **pow**, **sign** | Square root, power and sign (-1/0/1). |
| **sin**, **cos**, **tan** | Trigonometric functions; input is in radians. |
| **sin_degrees**, **cos_degrees**, **tan_degrees** | Trigonometric functions; input is in degrees, matching `Mathf`. |
| **asin_degrees**, **acos_degrees**, **atan2_degrees** | Inverse trigonometric functions returning degrees. |
| **deg2rad**, **rad2deg** | Converts between degrees and radians. |
| **lerp_unclamped** | Linear interpolation without clamping **t**. |
| **ping_pong**, **repeat** | Unity-style repeating and ping-pong value helpers. |
| **approximately** | Returns whether two numbers differ by less than `1e-6`. |
| **clamp** | Clamps to [value, minimum, maximum]. |
| **clamp01** | Clamps to the range 0–1. |
| **lerp** | Interpolates [start, end, t]; t is not clamped automatically. |
| **inverse_lerp** | Normalized position [start, end, value]. |
| **smoothstep** | Smooth interpolation [edge0, edge1, value]. |
| **move_towards** | Moves [current, target] by at most the supplied step. |
| **random** | Random decimal; one operand sets a range from zero, two set an interval. |
| **random_int** | Random integer including both endpoints. |

Example: **{"clamp": ["$health", 0, 100]}**. Use **concat** to join text;
**add** is numeric addition only.

### Text, logic and collections

| Expression | Behavior |
|---|---|
| **concat** | Joins operands converted to strings. |
| **string**, **number** | Converts to text/number; an invalid number becomes 0. |
| **length** | Length of a string, array or object; unsupported values return 0. |
| **contains** | Tests whether a collection contains an item or an object contains a key. |
| **index** | Reads an array item or object key, with an optional fallback. |
| **keys**, **values** | Array of object keys or values. |
| **equals**, **not_equals** | Equality comparisons. |
| **greater**, **less**, **greater_equal**, **less_equal** | Numeric comparisons. |
| **and**, **or**, **not** | Logical operations. |

**and** and **or** evaluate every operand; they do not short-circuit.
**min**, **max**, **add** and similar expressions require at least one operand.

### Vectors

Vectors use x, y, z order and three-number arrays.

| Expression | Result |
|---|---|
| **vector_add**, **vector_subtract** | Vector sum or difference. |
| **vector_scale** | Vector multiplied by a number. |
| **vector_lerp** | Interpolation between two vectors and t. |
| **vector_length**, **vector_distance** | Magnitude or distance. |
| **vector_normalize** | Unit direction; a zero vector stays zero. |
| **vector_dot**, **vector_cross** | Dot product and cross product. |

~~~json
{"vector_normalize": {"vector_subtract": ["$target_position", {"get_position": ""}]}}
~~~

### Input and entity properties

| Expression | Arguments |
|---|---|
| **input_pressed** | Key name; true while held. |
| **input_just_pressed**, **input_just_released** | One-step press/release checks. |
| **input_axis** | [negative key, positive key], returns -1, 0 or 1. |
| **mouse_pressed**, **mouse_just_pressed**, **mouse_just_released** | Numeric mouse button code. |
| **mouse_position**, **mouse_delta**, **mouse_scroll** | Pointer position, movement or wheel [x,y]. |
| **gamepad_button_pressed**, **gamepad_button_just_pressed**, **gamepad_button_just_released** | [button name, gamepad index]. |
| **gamepad_axis** | [axis name, gamepad index]. |
| **gamepad_count** | Number of detected gamepads. |
| **gamepad_connected** | Optional gamepad index (default 0); reports whether it is connected. |
| **has_tag** | [tag] on this entity, or [tag, entity]. |
| **get_position**, **get_rotation**, **get_scale** | Current entity Transform; optional x/y/z axis. |
| **get_entity_position** | [entity] or [entity, axis]; current entity is used if omitted. |
| **component_property** | [component, property] on the current entity. |

Keys include **W**, **SPACE**, **ESCAPE**, **LEFT** and **CTRL**. Gamepad
buttons include **A**, **B**, **X**, **Y**, **START**, **SELECT**,
**LEFT_BUMPER**, **DPAD_UP** and **LEFT_STICK**. Axes include **LEFT_X**,
**LEFT_Y**, **RIGHT_X**, **RIGHT_Y**, **LEFT_TRIGGER** and **RIGHT_TRIGGER**.
Gamepad indexes start at zero.

## 6. Actions and commands

Every action is an object with an **op** field. Actions in an array run from
top to bottom. Action blocks can be used in hooks, functions, messages, events
and nested commands.

### Conditions and loops

~~~json
{
  "op": "if",
  "when": {"greater": ["$health", 0]},
  "then": [{"op": "log", "message": "Alive"}],
  "else": [{"op": "set_active", "target": "$entity", "value": false}]
}
~~~

| Command | Fields |
|---|---|
| **if**, **when** | **when** or **condition**, **then** array, optional **else** array. |
| **repeat** | **count**, **do** or **body** block. |
| **while** | **while** or **condition**, **do/body** block. |
| **for_each** | Collection **in** or **values**, **do/body** block, optional **item** and **key** names. |
| **break** | Exits the nearest loop. |
| **continue** | Skips to the next iteration of the nearest loop. |

For an array, **item** is its value and **key** is its index. For an object,
they are its value and key. Each loop is limited to 10,000 iterations.

### State, collections and logging

| Command | Fields |
|---|---|
| **set_variable** | **name**, **value**. |
| **collection_append** | **name**, **value**; adds an item to an array. |
| **collection_remove** | **name**, **value**; removes an array item or object key. |
| **collection_clear** | **name**; clears an array/object. |
| **log** | **message**; writes diagnostics. |

~~~json
[
  {"op": "collection_append", "name": "inventory", "value": "key"},
  {"op": "log", "message": {"concat": ["Items: ", {"length": "$inventory"}]}}
]
~~~

### Functions, messages and modules

Local functions go in **functions**. Name parameters in **params**:

~~~json
{
  "functions": {
    "heal": {
      "params": ["amount"],
      "body": [
        {"op": "set_variable", "name": "health", "value": {"min": [100, {"add": ["$health", "$amount"]}]}},
        {"op": "return", "value": "$health"}
      ]
    }
  },
  "update": [
    {"op": "if", "when": {"input_just_pressed": "H"}, "then": [
      {"op": "call", "name": "heal", "args": [10]}
    ]}
  ]
}
~~~

| Command | Purpose |
|---|---|
| **call** | Calls a local function. |
| **run_system** | Runs a local user-defined system with arguments; optional **store** saves its return value. |
| **emit** | Alternate local function call. |
| **return** | Returns a value from a function. |
| **send_message** | Sends a named message to a target entity. |
| **call_script** | Calls a function or user-defined system in an attached JVS script or library module. |

Create **Assets/Scripts/combat_math.jvs** for a reusable module:

~~~json
{
  "version": 1,
  "functions": {
    "calculate_damage": {
      "params": ["base", "armor"],
      "body": [{"op": "return", "value": {"max": [0, {"subtract": ["$base", "$armor"]}]}}]
    }
  }
}
~~~

Call it from a gameplay script:

~~~json
{"op": "call_script", "script": "Assets/Scripts/combat_math.jvs", "function": "calculate_damage", "args": [20, 5], "store": "damage"}
~~~

**call_script** requires **script** and either **function** or **system**; it
also supports **args**, **target** and **store**. It first looks on the target entity for an attached
script by asset path, filename or Inspector list index. If it does not find an
attached script, it tries to load a project JVS module. A module is loaded on
first call and preserves its variables per caller instance and target entity.
Use this pattern to separate inventory, dialogue, combat, UI, audio or save
systems.

### Define your own systems and commands

The **systems** section lets you define named, reusable action sequences in
JVScript itself. A system can combine gameplay, UI, audio, entity, event and
other supported operations. Call it directly as an operation using the system
name; pass values through **params** and matching fields, and use **store** to
keep a returned result. **run_system** is also available for positional calls.

~~~json
{
  "version": 1,
  "variables": {"notice_count": 0},
  "systems": {
    "show_notice": {
      "params": ["label", "message", "sound"],
      "body": [
        {"op": "ui_set_text", "target": "$label", "value": "$message"},
        {"op": "ui_set_visible", "target": "$label", "value": true},
        {"op": "play_sound", "sound": "$sound"},
        {"op": "set_variable", "name": "notice_count", "value": {"add": ["$notice_count", 1]}},
        {"op": "return", "value": "$notice_count"}
      ]
    }
  },
  "start": [
    {"op": "find_entity", "name": "StatusLabel", "store": "status_label"},
    {"op": "show_notice", "label": "$status_label", "message": "Ready", "sound": "audio/ready.wav", "store": "notices_shown"}
  ]
}
~~~

This creates a project-specific command named **show_notice** without adding
Python code. Use the system name as **op** and provide its named parameters;
the optional **store** captures its return value. Systems can also call each
other with **run_system**, so you can build larger features from small
reusable pieces. Keep generic systems in a module file and call that file's
named system with **call_script** using **system** instead of **function**.
Each script instance keeps its own variables; parameters are local to the call.

User-defined operations run in the JVScript VM and can combine engine actions
into project-specific gameplay, UI, audio, scene and event behavior. Their
operation names are resolved from the **systems** section, so you do not need
to add each project command to the engine's built-in operation list. They run
with the same limits and safety checks as other JVScript actions.

These are custom script-level capabilities. Low-level device drivers or new
rendering/audio backends still need engine support; after the engine exposes a
safe operation, a project can wrap it in its own named JVS command.

### Cooldowns and delayed actions

| Command | Purpose |
|---|---|
| **once** | Runs **do** once per script instance lifetime for the given **name/key**. |
| **cooldown** | Runs **do** when a named cooldown is not active. Time is in seconds. |
| **delay** | Schedules **do/body** after the specified number of seconds. |
| **cancel_delay** | Cancels a scheduled action by **name/key**. |
| **invoke** | Schedules a local function by name; accepts **function**, optional **args**, **delay**, and **store**. |
| **invoke_repeating** | Repeatedly schedules a local function; use **delay**, **repeat_rate**, and a **name/key** to cancel it. |
| **cancel_invoke** | Cancels a scheduled or repeating function by **name/key**. |

~~~json
{
  "update": [
    {"op": "cooldown", "name": "spawn", "seconds": 2, "do": [
      {"op": "instantiate", "template": "Assets/Prefabs/coin.scene", "position": [0, 1, 0]}
    ]},
    {"op": "delay", "name": "close_door", "seconds": 1.5, "do": [
      {"op": "set_active", "target": "$entity", "value": false}
    ]}
  ]
}
~~~

A delay with an existing name replaces the pending delay with that name. An
unnamed delay receives an internal unique identifier. Timers use script delta
time.

### Transform and movement

| Command | Fields and behavior |
|---|---|
| **translate**, **move** | **vector** [x,y,z]; adds to position. |
| **set_position** | Sets position. |
| **rotate** | Adds Euler angles. |
| **set_rotation** | Sets Euler angles. |
| **scale_by** | Multiplies scale on each axis. |
| **set_scale** | Sets scale. |

Use **x**, **y** and **z** instead of **vector** if preferred. Euler angles are
in degrees. Multiply movement and rotation in update by **$dt**.

~~~json
[
  {"op": "translate", "vector": [0, 0, {"multiply": ["$speed", "$dt"]}]},
  {"op": "rotate", "vector": [0, {"multiply": [90, "$dt"]}, 0]}
]
~~~

### Entities and hierarchy

| Command | Fields and behavior |
|---|---|
| **set_enabled**, **set_active** | **target**, **value**; enables/disables an entity. |
| **destroy** | **target**, optional **delay** in seconds. |
| **set_entity_name** | **target**, **name**; renames and updates the scene name index. |
| **add_tag**, **remove_tag** | **target**, **tag**. |
| **find_entity** | Exact **name**, **store**. |
| **find_entities_by_tag** | **tag**, **store**. |
| **find_entities** | Optional **name**, **tag**, **layer**, **enabled** filters and **store**. |
| **get_parent** | Optional **target**, **store**. |
| **get_children** | **target**, **recursive**, **store**. |
| **set_parent** | **target**, **parent**, **keep_world**; null parent detaches. |
| **instantiate** | **template**, optional **position**, **rotation**, **parent**, **store**. |

Search is performed in the current scene. Filters in **find_entities** are
combined with AND. **get_children** returns Transform descendants.
**set_parent** changes the Transform hierarchy; **keep_world: true** preserves
the world transform. **instantiate** uses a prefab/scene asset supported by
the scene loader.

~~~json
[
  {"op": "find_entities", "tag": "Enemy", "enabled": true, "store": "enemies"},
  {"op": "get_children", "target": "$entity", "recursive": true, "store": "parts"},
  {"op": "set_parent", "target": "$weapon", "parent": "$entity", "keep_world": true}
]
~~~

### Components

| Command | Fields |
|---|---|
| **set_component** | **component**, **property**, **value**, optional **target**. |
| **get_component** | **component**, **property**, optional **target**, **store**. |
| **call_component** | **component**, **method**, optional **args**, **target**, **store**. |

Identify a component by its registered name, such as Transform, Animator,
Camera, AudioSource or UIButton, or by its class name. Private properties
starting with an underscore are not accessible. **call_component** does not
allow private methods or lifecycle methods start/update/fixed_update/
late_update/on_destroy.

~~~json
[
  {"op": "set_component", "component": "Camera", "property": "fov", "value": 75},
  {"op": "get_component", "component": "Health", "property": "value", "store": "health"},
  {"op": "call_component", "component": "Animator", "method": "play", "args": ["run"]}
]
~~~

## 7. UI

| Command | Fields and behavior |
|---|---|
| **ui_set_text** | **target**, **value** or **text**; sets UI text. |
| **ui_set_value** | **target**, **value**; sets a value/selected index/text according to the component. |
| **ui_get_value** | **target**, optional **component**, **property**, **store**. |
| **ui_set_visible** | **target**, **value**; enables/disables a UI component. |
| **ui_set_color** | **target**, RGB/RGBA **value**, optional **property**. |
| **ui_set_options** | **target**, **options** array for dropdown; comma-separated text is also accepted. |

By default, **ui_get_value** checks text input, dropdown, slider, checkbox,
button and text. A dropdown returns its selected text; set
**property: "selected_index"** to get the numeric index. Colors use values
from 0 to 1. RGB values receive an alpha of 1.

~~~json
[
  {"op": "ui_set_text", "target": "$label", "value": {"concat": ["Score: ", "$score"]}},
  {"op": "ui_set_options", "target": "$difficulty", "options": ["Easy", "Normal", "Hard"]},
  {"op": "ui_get_value", "target": "$name_field", "component": "UITextInput", "store": "player_name"},
  {"op": "ui_set_visible", "target": "$pause_menu", "value": true}
]
~~~

## 8. Animation and camera

| Command | Fields |
|---|---|
| **animation_play** | **target**, **name/clip**, optional **loop**, **speed**, **crossfade**, **store**. |
| **animation_stop** | **target**, optional **pause**; true pauses, otherwise stops. |
| **animation_speed** | **target**, **speed**. |
| **camera_set_fov** | **target**, **fov**, clamped to 1–179 degrees. |
| **camera_set_active** | **target**, **active**; when activated, other main cameras in the scene are unmarked. |
| **camera_configure** | **target**, **settings** object with public Camera component settings. |

Animation actions look for an Animator, TransformAnimator or SkeletonAnimator
component. Camera settings can include `is_main`, `priority`, `perspective`,
`fov`, `near_plane`, `far_plane`, `orthographic_size`, post-processing
settings (including HDR tone mapping), VR settings, culling layers, render
texture settings and `enabled`.
Values are checked against the Camera component's editor fields and numeric
ranges; unknown fields or invalid types fail with a JVScript error. Setting a
camera as main unmarks other main cameras in its scene. Transform actions also
accept an optional `target`, so a script can move and rotate a separate camera
entity.

~~~json
[
  {"op": "animation_play", "target": "$entity", "name": "run", "loop": true, "speed": 1, "crossfade": 0.2},
  {"op": "camera_configure", "target": "$camera", "settings": {
    "is_main": true,
    "perspective": true,
    "fov": 80,
    "near_plane": 0.1,
    "far_plane": 500,
    "post_processing_enabled": true,
    "post_exposure": 1.2,
    "vr_enabled": false
  }},
  {"op": "set_position", "target": "$camera", "vector": [0, 4, 8]},
  {"op": "set_rotation", "target": "$camera", "vector": [20, 0, 0]}
]
~~~

## 9. Audio

Use an asset path for audio files, for example **audio/door.wav** or
**Assets/Audio/door.wav**.

| Command | Fields and behavior |
|---|---|
| **play_sound** | **sound/path**, audio options, optional **target**, **store**. |
| **play_sound_at** | **sound/path**, **position**, audio options, optional **store**. |
| **network_play_sound** | Sound, position, **spatial**, audio options, **message_type**, **play_local**, **store**. |
| **play_music** | **music/sound/path**, **volume**, **loop**, **streaming**, **crossfade**. |
| **pause_music**, **resume_music** | Pause or resume music. |
| **stop_music** | Optional **fade_out** in seconds. |
| **stop_all_sounds** | Optional **bus**; without it, stops sounds on every bus. |
| **set_audio_volume** | **bus**, **volume** from 0 to 1. |
| **mute_audio_bus** | **bus**, **muted**. |

**play_sound** with **spatial: true** uses the target entity Transform position.
**play_sound_at** uses the supplied position. **network_play_sound** sends only
JSON sound parameters, not audio data; every client therefore needs the asset.

~~~json
{
  "start": [
    {"op": "play_music", "music": "audio/ambience.ogg", "volume": 0.6, "loop": true, "streaming": true, "crossfade": 0.5}
  ],
  "update": [
    {"op": "if", "when": {"input_just_pressed": "E"}, "then": [
      {"op": "play_sound", "sound": "audio/door.wav", "bus": "sfx", "volume": 0.8}
    ]}
  ]
}
~~~

## 10. Physics and raycasts

| Command | Fields |
|---|---|
| **physics_force** | **vector**, **dimension** 2d/3d, **target**, optional **store**. |
| **physics_impulse** | Same fields as force; applies an instant impulse. |
| **physics_velocity** | Same fields; sets body velocity. |
| **set_gravity** | **vector**, **dimension**; sets gravity for the selected physics space. |
| **physics_raycast** | **dimension**, optional **origin**, **direction**, **max_distance**, **target**, **store**. |
| **set_mouse_capture** | **value**; confines and hides the cursor when true, releases it when false. Requires an active window. |

The target body must be RigidBody3D or RigidBody2D. A 3D vector has three
values; 2D vectors have two. For a 2D raycast, provide both origin and
direction as [x,y]. In 3D, an omitted origin uses the target world position
and an omitted direction uses its forward vector. A raycast returns a
RaycastHit or null; a hit contains collider, point, distance and normal.

~~~json
{
  "update": [
    {"op": "if", "when": {"input_just_pressed": "SPACE"}, "then": [
      {"op": "physics_impulse", "dimension": "3d", "vector": [0, 6, 0]}
    ]},
    {"op": "physics_raycast", "dimension": "3d", "max_distance": 3, "store": "hit"}
  ]
}
~~~

## 11. Multiplayer

Network commands use the engine network manager. If the manager is unavailable,
they return a default empty result.

| Command | Parameters |
|---|---|
| **network_host** | **host**, **port**, **max_clients**, **password**, **store**. |
| **network_connect** | **host**, **port**, **timeout**, **password**, **store**. |
| **network_disconnect** | Disconnects the current client/server; optional **reason**. |
| **network_send** | **message_type/type**, JSON **payload**, **store**; sends to server. |
| **network_broadcast** | Type and payload; optional **exclude_peer_id**, **sender_id**, **store**. |
| **network_send_to_peer** | **peer_id**, type, payload, optional **sender_id**, **store**. |
| **network_poll** | Filters **event**, **message_type/type**, **store**, handler function **handle**. |
| **network_status** | Stores in **store**; default variable name is network. |
| **network_start_mode** | **mode/name**, optional **options**, **store**. |
| **network_set_match_state** | **state**, **value**. |
| **network_clear_mode** | Ends the active network game mode. |

Network payloads must contain serializable JSON data. Do not send entities,
components or audio player objects. **network_status** contains server,
connected, local_peer_id and peers. An event returned by **network_poll**
contains event, message_type, payload, sender_id, source and received_at.
**handle** names a function that receives each event as its first argument.

~~~json
{
  "start": [
    {"op": "network_connect", "host": "127.0.0.1", "port": 7777, "store": "connected"}
  ],
  "update": [
    {"op": "network_poll", "message_type": "game.score", "handle": "on_score"},
    {"op": "if", "when": {"input_just_pressed": "ENTER"}, "then": [
      {"op": "network_send", "message_type": "game.score", "payload": {"score": "$score"}}
    ]}
  ],
  "functions": {
    "on_score": {
      "params": ["packet"],
      "body": [
        {"op": "set_variable", "name": "last_score", "value": "$packet.payload.score"}
      ]
    }
  }
}
~~~

Validate score, inventory and damage on the server. A client message is a
request, not proof of valid game state. The network API does not synchronize
arbitrary entities; implement replication with your own messages.

## 12. AI and navigation

AI actions control the AgentNavigator component:

| Command | Parameters |
|---|---|
| **ai_find_target** | **tag**, **max_distance**, observer **target**, **store**. |
| **ai_set_target** | Navigator **target** and **destination/position** or **destination_entity**. |
| **ai_clear_target** | Optional **target**. |
| **ai_state** | Optional **target**, **store**; returns the navigator state. |

The scene needs a navigation graph/nodes. Target search selects the nearest
enabled entity with the tag in range, but does not check line of sight.

~~~json
{
  "variables": {"target": null},
  "update": [
    {"op": "cooldown", "name": "sense", "seconds": 0.5, "do": [
      {"op": "ai_find_target", "tag": "Player", "max_distance": 30, "store": "target"},
      {"op": "if", "when": {"not_equals": ["$target", null]}, "then": [
        {"op": "ai_set_target", "destination_entity": "$target"}
      ], "else": [{"op": "ai_clear_target"}]}
    ]}
  ]
}
~~~

## 13. Scenes, time and saving

| Command | Behavior |
|---|---|
| **load_scene** | **path/scene**, optional **mode** (default progressive). |
| **load_scene** callbacks | Optional **on_progress**, **on_complete**, and **on_error** names call local functions with the operation handle; **store** saves the handle. |
| **set_time_scale** | Sets game time; 1 is normal, 0 is paused. |
| **pause_game**, **resume_game** | Pause or restore the time scale. |
| **quit_game** | Asks the engine to quit. |
| **set_user_setting** | Saves a value under **key**. |
| **get_user_setting** | Reads **key** using **default** when unset and stores the result in a variable named after the key. |
| **update_user_settings** | Updates several settings from the **values** object; optional **store** saves the returned settings. |
| **save_user_settings** | Persists settings; optional **store** saves the resulting path. |
| **save_game_value** | Saves under save.<key>. |
| **load_game_value** | Loads save.<key> and stores it in a variable named after key. |

~~~json
[
  {"op": "save_game_value", "key": "best_score", "value": "$score"},
  {"op": "load_game_value", "key": "best_score", "default": 0},
  {"op": "load_scene", "path": "Assets/Scenes/menu.Scene", "mode": "progressive",
    "on_complete": "menu_loaded", "store": "scene_load"}
]
~~~

Scene callback functions receive the load-operation handle as their first
parameter, which exposes progress and completion/error details.

These save actions are for simple values. Design a separate serialization
format for large save games.

## 14. Complete gameplay example

This example combines WASD, jumping, physics, UI, score, messages, audio and an
event. Attach it to a player with a Transform and 3D body. Add a UI entity named
ScoreLabel to the scene.

~~~json
{
  "version": 1,
  "variables": {
    "speed": 5,
    "score": 0,
    "jump_force": 6,
    "can_jump": true,
    "score_label": null
  },
  "start": [
    {"op": "find_entity", "name": "ScoreLabel", "store": "score_label"},
    {"op": "ui_set_text", "target": "$score_label", "value": "Score: 0"}
  ],
  "update": [
    {
      "op": "translate",
      "vector": [
        {"multiply": [{"input_axis": ["A", "D"]}, "$speed", "$dt"]},
        0,
        {"multiply": [{"input_axis": ["S", "W"]}, "$speed", "$dt"]}
      ]
    },
    {
      "op": "if",
      "when": {"and": ["$can_jump", {"input_just_pressed": "SPACE"}]},
      "then": [
        {"op": "physics_impulse", "dimension": "3d", "vector": [0, "$jump_force", 0]},
        {"op": "play_sound", "sound": "audio/jump.wav", "bus": "sfx"},
        {"op": "set_variable", "name": "can_jump", "value": false}
      ]
    }
  ],
  "messages": {
    "collect": [
      {"op": "set_variable", "name": "score", "value": {"add": ["$score", "$arg0"]}},
      {"op": "ui_set_text", "target": "$score_label", "value": {"concat": ["Score: ", "$score"]}},
      {"op": "play_sound", "sound": "audio/collect.wav"},
      {"op": "event_emit", "event": "game.score_changed", "data": {"score": "$score"}}
    ]
  },
  "on_collision_enter": [
    {"op": "set_variable", "name": "can_jump", "value": true}
  ]
}
~~~

Collider and asset setup depends on the scene. The script cannot identify the
floor by itself; use tags, a raycast or a custom ground check in a real game.

## 15. Complete list of action names

| Area | Commands |
|---|---|
| Flow | **if**, **when**, **repeat**, **while**, **for_each**, **call**, **return**, **break**, **continue**, **once**, **cooldown**, **delay**, **cancel_delay**, **invoke**, **invoke_repeating**, **cancel_invoke**, **emit**. |
| Data | **set_variable**, **collection_append**, **collection_remove**, **collection_clear**, **log**, **warning**, **error**. |
| Transform | **translate**, **move**, **set_position**, **rotate**, **set_rotation**, **scale_by**, **set_scale**. |
| Entity | **set_enabled**, **set_active**, **destroy**, **set_entity_name**, **add_tag**, **remove_tag**, **find_entity**, **find_entities_by_tag**, **find_entities**, **get_parent**, **get_children**, **set_parent**, **instantiate**. |
| Components/systems | **add_component**, **remove_component**, **set_component**, **get_component**, **call_component**, **send_message**, **broadcast_message**, **call_script**, **event_emit**, **run_system**. |
| UI | **ui_set_text**, **ui_set_value**, **ui_get_value**, **ui_set_visible**, **ui_set_color**, **ui_set_options**. |
| Animation/camera | **animation_play**, **animation_stop**, **animation_speed**, **camera_set_fov**, **camera_set_active**, **camera_configure**. |
| Audio | **play_sound**, **play_sound_at**, **network_play_sound**, **play_music**, **pause_music**, **resume_music**, **stop_music**, **stop_all_sounds**, **set_audio_volume**, **mute_audio_bus**. |
| Physics/AI | **physics_force**, **physics_impulse**, **physics_velocity**, **physics_raycast**, **set_gravity**, **ai_find_target**, **ai_set_target**, **ai_clear_target**, **ai_state**. |
| Scene/time | **load_scene**, **set_time_scale**, **pause_game**, **resume_game**, **quit_game**, **set_user_setting**, **get_user_setting**, **update_user_settings**, **save_user_settings**, **save_game_value**, **load_game_value**, **set_mouse_capture**. |
| Multiplayer | **network_host**, **network_connect**, **network_disconnect**, **network_send**, **network_broadcast**, **network_send_to_peer**, **network_poll**, **network_status**, **network_start_mode**, **network_set_match_state**, **network_clear_mode**. |

## 16. Debugging and common problems

### Editor startup validation

When the editor loads, it scans the active project for `.jvs` and
`.jvscript` files and compiles each script before starting the scene. The
check validates JVScript operations and expressions and checks statically
named component methods against registered component APIs. It does not run
gameplay hooks or perform their side effects. Any validation failures are
reported with the script path and prevent the scene from starting until they
are fixed.

### The script does not load

- Validate JSON syntax, double quotes and commas.
- The root must be an object and the version must be 1.
- Check the exact action name and asset path.
- Make sure the extension is .jvs or .jvscript.
- Check that the script is selected in the JVScript Inspector component.

### An action does nothing

- Movement requires a Transform on the target entity.
- Physics requires the correct rigid body and 2D/3D dimension.
- UI actions require a UI component on the target.
- A call_script function or system must exist in the attached script or module; local systems must be declared under systems.
- find_entity searches for an exact name in the active scene only.
- Check that a condition is true and the target variable is not null.

### Performance and reliability

- Use a cooldown for expensive entity searches instead of searching every frame.
- Loops are limited to 10,000 iterations; function call depth is limited to 32.
- Multiply regular movement by delta time.
- Use events for reactions and modules for shared systems.
- Validate multiplayer state on the server; do not trust client score or damage.
- Network payloads must contain serializable data, not engine objects.

The current format version is JVScript 1. The .jvs and .jvscript extensions
are equivalent. This manual describes the allowlist in
**veltrix_engine/scripting/jvscript/runtime.py**; update it together with the runtime
when adding or changing operations.

## Updating this manual and its PDF

The Markdown file is the editable source of this manual. After changing it, run
`python docs/build_scripting_pdf.py` from the project root to recreate
**docs/scripting.pdf**. The PDF builder keeps each code example together on one
page when the example fits within the printable page area. If a future example
is taller than a page, shorten it or split it into clearly labeled smaller
examples so a beginner can follow it without losing context.
