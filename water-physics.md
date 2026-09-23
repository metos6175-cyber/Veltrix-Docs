# Water physics

Water physics is implemented in `veltrix_engine.physics.water_physics` and its component module. The feature is intended for 3D scenes and requires the appropriate water and rigid-body components.

Start with `examples/scene_water_physics_3d.py`. Copy the example into a small test scene before combining it with gameplay code.

Important concepts:

- **Buoyancy** applies an upward force based on how much of a body is below the water surface.
- **Drag** reduces velocity while submerged.
- **Water surface** defines the height and optional wave behaviour.
- **Rigid body** receives the resulting forces.

Tune mass, gravity, drag, and surface height together. If an object never floats, check that it has a supported collider and rigid body, and that its water volume overlaps the body.

