# Debug HUD

ZOA Equipment includes an in-game **Debug HUD** that helps you test inventory, equipment, container interaction, weapon modding, and UI theming without writing custom debug scripts.

The Debug HUD is intended for:

- Rapid iteration while authoring definitions (items, containers, weapon sets)
- Verifying runtime inventory behaviour (move/split/stack, drag & drop)
- Spawning test items into inventories
- Inspecting weapons and attachments
- Smoke-testing persistence/network hooks

> The Debug HUD is safe to ship disabled; it’s designed to be easy to remove from production builds.

---

## Adding the Debug HUD to a scene

Recommended options:

1. **Project Configurator** – Add the Debug HUD as part of the standard ZOA scene setup.
2. Add it manually by placing the `ZOAEquipmentDebugHUD` prefab/component into your scene.

In either case, make sure your scene also has:

- An **EventSystem** (UGUI) if you’re using UGUI panels (e.g., weapon inspector)
- An Input System setup if you want action-based toggles

---

## Item Spawner

The Item Spawner panel lets you create items from definitions and place them into a target inventory.

Typical workflows:

### Drag-to-inventory

1. Search/select an item definition (or a group)
2. Drag the spawned item from the spawner panel
3. Drop it onto a container/inventory UI panel

The UI will:

- Highlight **green** when the drop is valid
- Block (and provide a reason) when invalid

### Batch spawn to a selected inventory

1. Select multiple items (or a preset group)
2. Choose a destination inventory
3. Spawn all items in one action

This is useful for testing:

- Loadouts
- Loot tables
- Stacking behaviour

---

## Drag & Drop notes

Drag & drop requires both:

- A UI surface that implements “drop targets” (inventory cells, equipment slots, mount point slots)
- A cursor mode that allows mouse interaction

If your player controller locks the cursor (FPS-style), the recommended behaviour is:

- When Inventory UI / Debug HUD is opened → **unlock cursor**
- When all UI is closed → re-lock cursor

---

## Related docs

- [Inventory UI](inventory-ui.md)
- [Weapon Modding Inspector](weapon-modding-inspector.md)
- [UI Theme Manager](ui-theme-manager.md)
- [Project Configurator](project-configurator.md)
