# 🎒 ZOA.Inventory

Package: `com.zoa.inventory`

ZOA Inventory is the runtime + authoring foundation for all item placement operations.

---

## Definitions

### ItemDefinition (ScriptableObject)
Describes an item’s static properties:
- Display name
- Tags and category
- Max stack size
- Weight (base weight)
- Footprint (for grid inventories)
- Visuals: icon and silhouette

### InventoryDefinition (ScriptableObject)
Describes an inventory container:
- Shape definition (`GridShapeDefinition` or `BagShapeDefinition`)
- Capabilities (stacking, rotation, …)
- Ruleset / constraints

### Shape definitions
Two standard shapes ship today:

- **GridShapeDefinition**
  - Rows / columns
  - Allow rotation

- **BagShapeDefinition**
  - Max item count

### Rule sets
`InventoryRuleSetDefinition` references one or more constraint objects.

Constraints ship as Unity assets (ScriptableObjects) but are executed against core runtime state.

---

## Runtime state

The core runtime layer includes:

- `ItemInstance` — unique runtime item with `InstanceId`, `DefinitionId`, quantity
- `PlacedItem` — an item instance + placement metadata (position, orientation, etc.)
- `InventoryRuntime` — the “live” inventory state (shape kind + items + reservations)

Shape-specific state:
- `GridInventoryState`
- `BagInventoryState`

---

## Operations layer

Inventory manipulation is performed by an operations layer (Unity components typically wrap this).

Typical operations include:

- Add an item (with optional auto-placement / stacking)
- Remove quantity from an item stack
- Move an item between inventories
- Rotate an item (grid inventories)
- Query if a placement is valid (constraints + collisions + bounds)

**Important:** inventories are mutated through operations so constraints are always applied consistently.

---

## Constraints (rules)

Constraints provide policy for what can be placed where.

Common constraints in the current implementation include:
- Allow by tag (e.g., slot only accepts items tagged `equip:Chest`)
- Allow by equipment slot (slot-driven filtering)
- Max weight constraint
- Disallow nested containers (for container items like backpacks)

In practice:
- Constraints receive an `InventoryContext` containing inventory + item info
- Constraints return allow/deny with a reason string for debugging/UI

---

## Unity components

### InventoryComponent
The primary MonoBehaviour wrapper around `InventoryRuntime`. It:
- References an `InventoryDefinition`
- Owns/creates the runtime state
- Exposes helper methods for UI and gameplay logic

### Inventory views
The project includes view interfaces and sample UI components (see **UI and Visuals** and **Demos and Samples**).

---

## Visuals

`ItemIconUtility` can generate fallback icons at runtime if an item has no explicit icon assigned.

The sample demo UI uses:
- Silhouette background for footprint preview
- Icon overlay for item icon
- Stack count rendering
- Attachment overlays for weapons

(See **UI and Visuals**.)