# Mods and project scripts

A mod is a folder of assets and Python code loaded as a project extension. Keep mod code isolated from engine internals.

Recommended layout:

```text
my_mod/
├─ manifest.json
├─ scripts/
├─ assets/
└─ scenes/
```

Use unique names, validate user-provided paths, and never execute downloaded Python code unless you trust its source. Test a mod in a separate project and pin its dependencies. The loader implementation is in `veltrix_engine/scripting/mod_loader.py`; its current behaviour is the authority for manifest fields.

