# 🛡️ ZOA.Equipment

Package: `com.zoa.equipment`

ZOA Equipment composes ZOA Inventory + Weapon Modding into gameplay-ready systems:

- Equipment slots (worn gear)
- World containers (loot boxes, chests)
- Container items (items that contain their own inventories, e.g., backpacks)
- A unified editor experience (Control Center + Definition Studio + Icon Studio)
- Demo tooling (scene/UI/definition generators)

---

## Definitions

### EquipmentSlotDefinition

An equipment slot is an `InventoryDefinition` with:

- A **slotId** (e.g., `Chest`, `Back`, `Hands`)
- A shape definition (often a “bag” shape with max 1 item)
- A ruleset/constraints (e.g., only allow items tagged `equip:Chest`)

### EquipmentLoadoutDefinition

A loadout is a list of slot definitions used to configure an `EquipmentComponent` at runtime.

### ContainerItemDefinition

A container item defines:

- Which inventory definition it contains (the internal inventory)
- Whether nested containers are allowed
- Optional constraints (weight limits, allowed item tags, etc.)

---

## Runtime components

### EquipmentComponent

Attach to a player (or any entity that can have equipment).

Responsibilities:

- Builds the equipment slot inventories from a loadout definition
- Exposes access to slot inventories by slot id
- Publishes events for UI updates

### ContainerComponent

Attach to a world object (loot box, storage chest, body, etc.).

Responsibilities:

- Owns an inventory representing the container contents
- Provides an interaction surface for opening/looting

### ContainerItemInventoryService

Tracks inventories that are *embedded* in items (e.g., a backpack item in a player inventory that itself has an internal inventory).

Enables:

- “Open backpack” → show backpack inventory UI
- Save/load embedded inventories
- Constraints against container nesting

---

## Editor tooling

### Control Center

- **Tools → ZOA → Equipment → Control Center (UITK)**

Used for:

- demo generation
- plugin selection (networking/persistence)
- runtime inspection (inventories/equipment/weapons)
- Icon Studio integration

### Definition Studio

- **Tools → ZOA → Equipment → Authoring → Definition Studio**

Used for:

- creating and browsing item definitions
- creating equipment slot/loadout/container definitions
- creating weapon taxonomy and weapon definitions

### Icon Studio

Integrated into the Control Center.

Used for:

- generating icons and silhouettes from 3D prefabs
- batch processing for content packs

---

## Runtime debug UI

The runtime debug HUD (`ZOAEquipmentDebugHUD`) is intended for:

- Rapid iteration
- Seeing inventory and equipment state live
- Inspecting weapon mod configuration at runtime

For production UI, build a dedicated UI layer (UGUI, UITK runtime, or your existing UI framework).