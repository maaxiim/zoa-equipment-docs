# 🖥️ Inventory UI

ZOA’s runtime UI is designed around a simple principle:

> **Inventories are gameplay state. UI is a view that can be bound/unbound at runtime.**

This is what allows you to support:

- A single player with multiple bags and pockets
- Dozens (or hundreds) of loot containers in a scene
- Multiple local UIs (multiplayer, split-screen, spectators)

## UI building blocks

### Inventory state components

At runtime you will typically interact with:

- `InventoryComponent` — an inventory you can add/move/remove items from
- `EquipmentComponent` — an equipment container (slot-based) that also owns inventories

Each inventory should have a stable identity so it can be saved/loaded and networked.

### ZOAEquipmentInventoryUIScreen

`ZOAEquipmentInventoryUIScreen` is an IMGUI-based runtime screen that can render:

- **Grid inventories** (bags/backpacks) as row × column cells
- **Equipment inventories** as semantic slots (head at top, torso center, etc.)

It is designed to:

- Auto-discover relevant inventories (player inventory, equipment, loot)
- Be driven by `InputActionProperty` fields
- Be instantiated multiple times if your UI layout needs separate panels

#### View modes: Panels vs Stacked

ZOA’s runtime Inventory UI can present inventories in two ways:

- **Panels view**: each bound inventory gets its own panel (best for Tarkov-style side-by-side layouts, or when multiple containers are open).
- **Stacked view**: all inventories are rendered in a single scrollable view, one after another (useful for debugging or when you want a compact layout).

A runtime toggle in the Inventory UI lets users switch between these modes without changing code.


#### Input actions

The screen exposes input action properties such as:

- Toggle inventory UI
- Close UI

If you do not assign actions, it will fall back to sensible defaults (keyboard + gamepad).

> See **Input System** for guidance on dragging actions/references into `InputActionProperty` fields.

### ZOAInventoryUIScreenManager

For demos and rapid prototyping, ZOA also includes a lightweight runtime manager:

- `ZOAInventoryUIScreenManager`

It exists to solve the common “loot container binding” problem:

- Player inventory UI is always bound to the player inventory
- Equipment UI is bound to the player equipment
- Loot UI is dynamically bound to the currently opened loot container

The **Project Configurator** tool can add this manager to a scene automatically.

## Binding patterns

### Pattern 1: One UI per inventory

Use this when you want multiple inventories visible at once (e.g., pockets + backpack + equipment):

- Create multiple UI panels.
- Each panel binds to a specific `InventoryComponent`.

Pros:

- Very clear UX
- No swapping logic

Cons:

- More screen real estate

### Pattern 2: One UI that swaps inventory sources

Use this for loot containers or interactables:

- Keep a single “Loot” UI panel.
- When the player opens a container, bind that UI to the container’s inventory.
- When the player closes, unbind.

Pros:

- Scales to 100s of containers
- Keeps UI simple

Cons:

- Requires binding logic

This is the default approach used by `ZOAInventoryUIScreenManager`.

### Pattern 3: Multiple players

Recommended approach:

- Each local client has its own UI instance.
- Each UI instance binds to the local player’s inventory + equipment.
- Loot UI binding is per-local-player.

In networked games, inventory/equipment state is authoritative on the server and replicated to clients via the networking adapter.

## Integrating Weapon Modding Inspector

A common workflow is:

- Right-click a weapon in the inventory UI
- Open the **Weapon Modding Inspector**
- Drag or click attachments to install/remove

ZOA provides a runtime inspector prefab (`WeaponModdingInspectorUI`).

Typical integration pattern:

1. Inventory UI detects the item the user clicked.
2. If it is a weapon (or any item with mount points), call:

   - `WeaponModdingInspectorUI.Open(weaponItem, sourceInventory)`

3. The inspector uses `WeaponInstanceService` to install/detach attachments.

See **Runtime Weapon Modding Inspector** for more.

## UI technology notes

- `ZOAEquipmentInventoryUIScreen` is IMGUI-based (works in any render pipeline).
- The Weapon Modding Inspector UI is uGUI-based (Canvas + TextMeshPro).
- The Control Center and some editor tools are UI Toolkit-based.

This mix is deliberate:

- IMGUI is fast to iterate for debug + sample UI.
- uGUI is a stable runtime choice for shipping UI.
- UI Toolkit is great for editor tooling.
