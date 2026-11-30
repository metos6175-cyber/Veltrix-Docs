# JVScript reusable systems

JVScript supports project-wide gameplay systems through named scene events,
reusable script modules, UI actions and entity queries. These features use the
same API in 2D, 3D, UI-driven games and multiplayer projects.

## Events and signals

Declare handlers at the script root under `events`. `event_emit` publishes to
all handlers in the active scene. A handler receives `event` and `payload`,
`event_name`, `sender`, and its own `entity`.

```json
{
  "events": {
    "game.score_changed": [
      {"op": "ui_set_text", "target": "$entity", "value": {"concat": ["Score: ", "$event.score"]}}
    ]
  },
  "messages": {
    "add_score": [
      {"op": "event_emit", "event": "game.score_changed", "data": {"score": "$arg0"}}
    ]
  }
}
```

UI buttons emit `ui.click`; dropdowns and text inputs emit `ui.change`. Payloads
contain the control entity and the clicked action/text or changed value/index.
Project event names are free-form, for example `inventory.item_added` or
`match.started`.

## Reusable modules

Use `call_script` to invoke a named function in an attached JVS script or a
project `.jvs`/`.jvscript` asset. Modules load on first call and retain their
own variables for the caller and target entity.

```json
{
  "version": 1,
  "functions": {
    "calculate_damage": {
      "params": ["base", "armor"],
      "body": [
        {"op": "return", "value": {"max": [0, {"subtract": ["$base", "$armor"]}]}}
      ]
    }
  }
}
```

Call it with:

```json
{"op": "call_script", "script": "Assets/Scripts/combat_math.jvs", "function": "calculate_damage", "args": [20, 5], "store": "damage"}
```

This pattern can package combat, inventory, audio, save data, UI, or other
systems as reusable project assets. Modules execute as JVScript and do not
require Python callbacks.

## Project-defined systems and commands

Put action blocks under the root `systems` object to create reusable commands
without writing Python. A system accepts named parameters, can call the engine
operations available in JVScript, and can return a value. Use a system name as
the `op` value and pass its named parameters. For positional calls,
`run_system` is also available:

```json
{
  "systems": {
    "apply_damage": {
      "params": ["health", "amount"],
      "body": [
        {"op": "return", "value": {"max": [0, {"subtract": ["$health", "$amount"]}]}}
      ]
    }
  },
  "update": [
    {"op": "apply_damage", "health": 100, "amount": 25, "store": "remaining_health"}
  ]
}
```

A reusable module may expose either functions or systems. Use `call_script`
with `system` to invoke one from another file:

```json
{"op": "call_script", "script": "Assets/Scripts/ui_tools.jvs", "system": "show_notice", "args": ["Ready"], "store": "result"}
```

These user-defined systems compose operations supported by the runtime. They
let a project define its own higher-level gameplay, UI and audio workflows. A
new low-level capability still needs a runtime operation or component that
exposes it; a system definition can then compose it with the rest of the
project logic.

## Keyboard, mouse, gamepad and VR input

JVScript input expressions query the engine's active `InputManager`. Existing
keyboard and mouse queries work alongside gamepad buttons/axes and named input
actions. Gamepad indices default to `0`; stick expressions return `[x, y]`.
VR hand names are `"left"` or `"right"`, and button/axis names match the
`VRButton` values such as `"trigger"`, `"squeeze"`, and `"thumbstick_x"`.

```json
{
  "update": [
    {"op": "if", "condition": {"input_action_just_pressed": "jump"}, "then": [
      {"op": "set_variable", "name": "jumped", "value": true}
    ]},
    {"op": "set_variable", "name": "move_x", "value": {"gamepad_axis": ["LEFT_X", 0]}},
    {"op": "set_variable", "name": "left_stick", "value": {"gamepad_left_stick": 0}},
    {"op": "set_variable", "name": "vr_pose", "value": {"vr_controller_pose": "right"}},
    {"op": "if", "condition": {"vr_button_just_pressed": ["right", "trigger"]}, "then": [
      {"op": "vr_haptic", "hand": "right", "duration": 0.12, "amplitude": 0.8}
    ]}
  ]
}
```

Available queries include `input_action_pressed`, `input_action_just_pressed`,
`input_action_just_released`; `gamepad_button_pressed`,
`gamepad_button_just_pressed`, `gamepad_button_just_released`, `gamepad_axis`,
`gamepad_count`, `gamepad_left_stick`, `gamepad_right_stick`, and
`gamepad_trigger`; plus `vr_available`, `vr_running`, `vr_button_pressed`,
`vr_button_just_pressed`, `vr_button_just_released`, `vr_axis`,
`vr_controller_pose`, and `vr_hmd_pose`. A pose is a data object containing
`position`, `orientation` (quaternion in xyzw order), `forward`, and `valid`.
When an optional device or XR session is unavailable, state queries return
false, zero, or an invalid default pose.

Use the `gamepad_rumble` action for gamepad vibration. Its `strong` and `weak`
intensities are clamped to `[0, 1]`, `duration` is in seconds, and
`gamepad_index` selects the controller. `vr_haptic` queues a pulse for the
selected hand; its amplitude is clamped to `[0, 1]`, duration is in seconds,
and frequency is in hertz.

## UI values and events

```json
{"op": "ui_set_text", "target": "$label", "value": "Ready"}
{"op": "ui_set_value", "target": "$name_input", "value": "Player 1"}
{"op": "ui_get_value", "target": "$name_input", "store": "player_name"}
{"op": "ui_get_value", "target": "$quality_menu", "component": "UIDropdown", "property": "selected_index", "store": "quality_index"}
{"op": "ui_set_visible", "target": "$panel", "value": true}
{"op": "ui_set_color", "target": "$label", "property": "text_color", "value": [0.4, 0.8, 1, 1]}
{"op": "ui_set_options", "target": "$quality_menu", "options": ["Low", "Medium", "High"]}
```

`ui_get_value` reads common values from text inputs, dropdowns, buttons and
text elements. A dropdown returns its selected option text by default; set
`property` to `selected_index` to get its numeric index. `ui_set_options`
updates a dropdown. `ui_set_color` accepts RGB or RGBA values; supported color
properties depend on the UI component.

## Entity queries and hierarchy

```json
{"op": "find_entities", "tag": "Enemy", "enabled": true, "store": "enemies"}
{"op": "get_parent", "target": "$entity", "store": "owner"}
{"op": "get_children", "target": "$entity", "recursive": true, "store": "parts"}
{"op": "set_parent", "target": "$weapon", "parent": "$player", "keep_world": true}
```

`find_entities` can filter by exact `name`, `tag`, `layer` and `enabled` state.
It searches entities in the current scene. `get_parent` and `get_children`
query the Transform hierarchy; children are direct unless `recursive` is true.
`set_parent` can preserve the child's world position, rotation and scale with
`keep_world`.
