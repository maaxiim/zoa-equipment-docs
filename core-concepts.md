# 🧠 Core Concepts

ZOA Equipment is explicitly designed around three principles:

1. **Definitions are static and data-driven** (ScriptableObjects in Unity).
2. **Runtime state is isolated and serializable** (pure C# models in `Runtime/Core`).
3. **Unity integration is a thin layer** over the core (components, settings, Editor tooling).

This section explains the model so you can extend it without breaking contracts.

---

## Core vs Unity code

Each package is split into two layers:

- `Runtime/Core`  
  Pure C# domain types. No Unity dependencies. This is the layer intended to be reused across multiple assets without Unity meta-file friction.

- `Runtime/Unity`  
  ScriptableObject definitions, MonoBehaviours, Editor tools, and integration.

**Rule of thumb:** if it needs a `MonoBehaviour` or `ScriptableObject`, it belongs in `Runtime/Unity`.

---

## Definitions vs instances

### Definitions (ScriptableObjects)
Examples:
- `ItemDefinition`
- `InventoryDefinition` (inventory “container” rules + shape + capabilities)
- `GridShapeDefinition` / `BagShapeDefinition`
- `WeaponDefinition` / `AttachmentDefinition`
- `EquipmentSlotDefinition`
- `InventoryRuleSetDefinition`

These are “static” and referenceable in assets, prefabs, and authoring tools.

### Runtime instances (pure C#)
Examples:
- `ItemInstance`
- `InventoryRuntime`
- `PlacedItem`
- `WeaponInstance` / `AttachmentInstance`

These represent **player/runtime state** and are the objects you save/load, replicate over the network, and mutate during gameplay.

---

## Identifiers

The system uses lightweight IDs to connect runtime state back to definitions:

- `DefinitionId` — points at a ScriptableObject definition (by ID)
- `InstanceId` — identifies a unique runtime instance

This avoids storing direct Unity object references in save data.

---

## Inventory shapes

Inventories are driven by **shape descriptors** rather than by proliferating many inventory subclasses.

Two primary shape kinds exist in the current implementation:

- **Grid** — items have footprints and positions (matrix inventory)
- **Bag** — items are count-based (e.g., “slot can contain up to N items”)

The shape kind + shape descriptor are stored in runtime state, making it possible to:
- Have many inventories with different shapes at runtime
- Serialize shape kind into save data
- Apply a consistent operations layer over different shapes

---

## Capabilities

`InventoryCapabilities` is a flags enum that describes what an inventory supports, for example:

- Stacking
- Rotation

Capabilities are evaluated by the operations layer and by constraints.

---

## Constraints and rule sets

Rules are expressed as constraints. A constraint is typically:

- “Allow by tag”
- “Allow by equipment slot”
- “Max weight”
- “Only allow a specific item category”
- “Disallow nested containers”

Rule sets are attached to inventory definitions and applied by inventory operations.

---

## Registries

Two registry patterns appear repeatedly:

- **Definition registry** (e.g., `DefinitionRegistry`)  
  Resolves `DefinitionId` → definition object at runtime.

- **Backend registries** (networking + save)  
  Maintain a list of providers and an active provider selection.

This is how ZOA supports “pluggable” implementations.

---

## Events for UI refresh

Runtime services (inventory operations, weapon instance services, etc.) publish events when state changes.

UI components (debug HUDs, inventory panels) should **subscribe to events** and update visuals (icons, overlays, stack count, silhouette, etc.) without polling.