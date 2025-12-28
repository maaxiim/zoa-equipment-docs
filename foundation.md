# 🧱 ZOA.Foundation

Package: `com.zoa.foundation`

ZOA Foundation provides the shared building blocks used across all other ZOA packages.

The package is intentionally split into:

- **Core namespace / assembly**: reusable code with minimal (or zero) Unity dependencies
- **Unity layer**: ScriptableObject assets, editor tooling, and Unity-specific integrations

This split makes it easier to reuse ZOA Foundation across multiple packages/assets without creating fragile cross-package dependencies or `.meta` conflicts.

---

## What’s inside

### Core (no Unity dependencies)

- Grid primitives: `GridCoord`, `GridSize`, `Orientation`
- Identifier types: `DefinitionId`, `InstanceId`
- Registry patterns: definition lookup by ID
- Capability flags and bitmasks (used by inventory/equipment constraints)
- Multiplayer abstraction surfaces:
  - `INetworkBackend`
  - `INetworkBackendProvider`
  - `NetworkRole`

### Unity layer

- Definition database + registry (`GameDatabase`, `DefinitionRegistry`)
- Input System helpers + defaults (`ZOAInputHelper`, `ZOAInputDefaults`)
- Networking backend registry + settings (`NetworkBackendRegistry`, `NetworkSettings`)
- Iconography utilities (Icon Studio renderer/post-processing building blocks)
- Editor utilities for creating settings assets and rebuilding the database

---

## GameDatabase and DefinitionRegistry

### GameDatabase

A `GameDatabase` asset contains references to definitions and provides a stable “root” for runtime lookup.

A default database is typically created under:

- `Assets/Resources/ZOA/GameDatabase.asset`

### DefinitionRegistry

At runtime, the `DefinitionRegistry` resolves IDs into definitions.

Why this matters:

- Save data stores IDs (not direct asset references)
- Networking messages store IDs (not direct asset references)
- The registry is your bridge back to content at runtime

---

## Input System building blocks

ZOA.Foundation includes `ZOAInputDefaults`, which creates sensible default `InputAction` bindings at runtime.

It also includes `ZOAInputHelper.ResolveAction(...)` which safely selects:

- An explicitly assigned `InputActionProperty` / `InputActionReference`
- Or a fallback default action if the reference is missing

This is critical when shipping “drop-in” prefabs that must work out-of-the-box.

(See **Input System** for full details.)

---

## Multiplayer networking abstraction

ZOA.Foundation intentionally avoids forcing a single networking stack.

Instead, it defines a small interface surface that higher-level systems can target, while adapters translate to specific libraries.

Out of the box, ZOA provides adapters for:

- **Netcode for GameObjects**
- **Netick**

(See **Networking** for details and configuration.)

---

## Editor utilities

Menu items live under:

- **Tools → ZOA → Foundation → …**

Common actions include:

- Creating a `NetworkSettings` asset
- Rebuilding the default `GameDatabase`
- Running Icon Studio post-processing utilities (as used by other tools)