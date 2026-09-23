# Troubleshooting the EXE editor

## The editor does not start

Start the EXE from its complete extracted folder. Do not move the executable
away from its asset folders. If Windows blocks it, use the file Properties
dialog and allow the file, then check the graphics driver.

## A script does nothing

Check that the Python Script component is enabled, the script path is correct,
the class inherits from `Behaviour`, and the entity is enabled. Scripts run
in Play mode. Read the error shown in the status area or terminal window.

## A field or component is missing

Select the correct entity and expand its Inspector sections. Some components
only have runtime behaviour and some actions only work in Play mode.

## A model or texture is invisible

Check the project-relative path, camera position, active camera, lighting,
material, scale, and whether the entity is enabled or hidden.

## Physics behaves strangely

Use `fixed_update(dt)` for physics-driven code. Check that the rigid body
and collider types match, and avoid writing a dynamic body's Transform every
frame.

## Play mode changed the scene

Runtime changes are not authored changes. Stop Play mode, restore the desired
values in the Inspector, and save the scene with Ctrl+S.
