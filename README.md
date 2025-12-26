# ZOA Equipment

ZOA Equipment is a modular Unity package suite for building:

- **Survival / extraction / tactical** inventories
- **Equipment slots** (body, belt, hands, backpack, etc.)
- **Container items** (items that contain inventories)
- **Weapon modding** (mount points + attachments)
- **Pluggable persistence** (save/load backends)
- **Pluggable networking** (multiplayer-ready abstractions)
- **Editor-first tooling** (UI Toolkit Control Center, Definition Studio, Icon Studio)

The system follows a deliberate split:

- **ScriptableObject definitions** for static / authored data (items, weapons, attachments, taxonomy, rules)
- **Runtime instances** for dynamic state (item stacks, placed items, weapon instances, mounted attachments, inventories)

---

## Packages

These packages are designed to be used together, but can be adopted incrementally.

- **com.zoa.foundation**
  - Core namespace and reusable primitives (IDs, grid, events, registry patterns)
  - Editor tooling used by other packages (database builder, icon generation utilities)

- **com.zoa.inventory**
  - Inventory runtime (instances, stacks, placement) + rules/constraints
  - Supports multiple shapes via a single runtime model (grid, bag, matrix), configured via definition/state

- **com.zoa.weaponmodding**
  - Weapon runtime instances + attachment graph
  - Weapon taxonomy definitions (sets/manufacturers/families/classes/calibers/models)

- **com.zoa.equipment**
  - Equipment containers and equipment slots
  - Editor Control Center (UITK) and Definition Studio (UITK)
  - Icon Studio integration (high-quality icon/silhouette generation)

- **com.zoa.persistence**
  - Save/load orchestration and pluggable save backends
  - Default local filesystem backend, plus optional database-oriented backends (see Persistence)

---

## Key capabilities

### Inventory and equipment

- Multiple inventory “shapes” (grid/bag/matrix) via **definition-driven configuration**
- Stack rules (max stack size) and weight constraints
- Equipment slots with filters/constraints (tags, equipment slot constraints, item type constraints)
- Container items (e.g., backpacks) with their own internal inventory state

### Weapon modding

- Weapon definitions define **mount points** (static authoring)
- Weapon instances store **installed attachments** (dynamic runtime state)
- Attachments can provide additional mount points (nested graphs)
- Taxonomy supports:
  - **Weapon Set** → **Manufacturer** → **Family**
  - **Class** (pistol/AR/etc.) and **Caliber**
  - **Weapon Model** (ties taxonomy together)
  - **Weapon Definition** (an ItemDefinition with mount points)

### UI and visuals

- **Control Center (UITK)**: unified inspector/debug/authoring hub
- **Definition Studio (UITK)**: browser + creator for all definitions, plus a weapon taxonomy workflow
- **Icon Studio**: render icons/silhouettes from 3D prefabs (HDRP-friendly, no hard pipeline dependency)
- Runtime inventory UI patterns (grids, stacks, silhouettes, attachment-aware visuals)

### Multiplayer-ready

- Multiplayer designed into ZOA.Foundation via **pluggable networking abstractions**
- Out-of-the-box adapters for:
  - **Netick**
  - **Netcode for GameObjects**

### Persistence

- Pluggable save backend architecture
- Default: **Local filesystem** backend
- Optional: database backends (e.g., **SQLite**, **MySQL**, **Redis**) for server-authoritative workflows

---

## Demos, samples, and content packs

ZOA uses Unity’s **Samples** workflow so demo content is optional and removable.

- The **Equipment Demo** sample includes:
  - demo definitions
  - demo UI prefabs
  - demo scene generator
  - a runtime debug HUD

Optional **Content Packs** can be imported (or installed) to add curated weapon sets for specific genres without cluttering your base project.

---

## License and support

This documentation describes the current feature set and intended integration patterns. Package licensing/support is defined by your distribution channel.
