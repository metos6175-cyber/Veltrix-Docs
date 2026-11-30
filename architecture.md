# Veltrix Engine architecture

## Runtime ownership

`Engine` owns the application lifecycle, the active `Scene` and the runtime
subsystems.  Subsystems are registered in `Engine.subsystems`, which provides
one stable lookup and shutdown path while legacy attributes such as
`engine.renderer` remain available.

```python
from veltrix_engine import Engine


class Telemetry:
    def cleanup(self):
        pass


engine = Engine()
telemetry = engine.register_subsystem("telemetry", Telemetry())
assert engine.get_subsystem("telemetry") is telemetry
```

Subsystems are cleaned up once, in reverse registration order.  A subsystem
should expose `cleanup()` (or `shutdown()` when it is an external service).
Registration names must be unique unless replacement is explicitly requested:

```python
engine.register_subsystem("telemetry", replacement, replace=True)
```

## Extension direction

New engine features should follow these boundaries:

- `core` owns lifecycle, scene/entity contracts and shared services.
- `rendering`, `physics`, `audio`, `input` and `network` own their runtime
  implementation and expose a small manager API.
- `editor` adapts runtime APIs for authoring and should not become a dependency
  of the packaged game runtime.
- Plugins should register services or components instead of modifying engine
  internals directly.

## Core layout

The `core` package is grouped by responsibility:

- `core/ecs` contains components, entities, transforms, and ECS data storage.
- `core/runtime` contains the engine lifecycle, scene, and subsystem registry.
- `core/animations` contains animation components and clip helpers.
- `core/project` contains project paths, settings, build-system discovery, and
  version metadata.
- `core/diagnostics` contains startup checks and diagnostics.

Legacy imports such as `veltrix_engine.core.entity` remain available through
the core package's compatibility importer. New code should import from the
domain package that owns the implementation.

## Rendering layout

The rendering package groups entry points by rendering domain:

- `rendering/three_d` contains the 3D renderer entry point and the public 3D
  rendering components, materials, meshes, shaders, and shadow support.
  `renderer.py` coordinates frame setup; `mesh_geometry.py`,
  `mesh_batching.py`, `shader_pipeline.py`, `reflection_pipeline.py`,
  `basic_shadows.py`, `shadow_maps.py`, `render_workers.py`, and
  `sky_panorama.py` keep rendering systems in focused modules.
- `rendering/two_d` owns the 2D scene pass, its unlit mesh pipeline, background
  drawing, and 2D lights. 2D scenes do not run the 3D shadow, reflection,
  particle, or text passes. The broader UI manager, widgets, and scene UI
  components live in the separate `ui` package.
- `rendering/vr` contains OpenXR eye-camera helpers and the runtime entry point;
  unsupported platform graphics bindings fall back to desktop stereo preview.
- `rendering/post_processing` contains serializable post-processing profiles.
- `rendering/common` owns shared render configuration, helpers, and render
  textures.
- `rendering/shader` owns the shader program implementation, source loader,
  and GLSL assets.

The 3D renderer uses its GLSL shader path for mesh draws and reports per-frame
`shader_draw_calls` and `fixed_function_draw_calls` in render statistics. Legacy
GLSL 1.20 sources are upgraded to GLSL 3.30 core syntax on contexts that support
it; older contexts retain the legacy shader path. Directional-light CSM renders
up to four cascades into a 2x2 shadow atlas, while EVSM stores four exponential
depth moments in an RGBA floating-point texture.

Older imports such as `veltrix_engine.rendering.renderer` and
`veltrix_engine.rendering.openxr_renderer` remain supported through aliases
registered by the rendering package. New code should prefer the domain paths
(`rendering.three_d`, `rendering.two_d`, `rendering.vr`, `rendering.shader`),
or `rendering.common` for shared renderer utilities.

When adding a subsystem, register a factory before calling `initialize()`.
Factories are lazy, receive the engine instance, and may declare the services
they require:

```python
def create_telemetry(engine):
    return Telemetry(engine)


engine.register_subsystem_factory(
    "telemetry",
    create_telemetry,
    depends_on=("renderer",),
)
engine.initialize()
```

Factories run in dependency order; missing dependencies and cycles fail
explicitly. A factory should return a service with deterministic
`cleanup()` (or `shutdown()`) behavior. If startup fails, already-created
services are cleaned up in reverse order. For an already-created service, use
`register_subsystem()` directly. Keep compatibility attributes only when
existing public scripts need them; new code should use `get_subsystem()` when
it does not need to know the concrete engine field name.

## Resource lifecycle

`ResourceManager` caches CPU-side meshes and audio sources and owns cached
GPU textures. `Engine.set_scene()` preloads assets referenced by mesh,
particle, and audio components before starting the scene. When a compatible
OpenGL context is current, mesh buffers and textures are also prepared on that
context; GPU objects are never persisted to disk because they belong to the
active driver/context. Multi-mesh model loads are cached by resolved path.
