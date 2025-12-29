![ZOA Equipment](assets/brand/zoa-logo.png)

# ZOA Equipment

ZOA Equipment is a modular Unity package suite for building:

- **Survival / extraction / tactical** inventories
- **Equipment slots** (body, belt, hands, backpack, etc.)
- **Container items** (items that contain inventories)
- **Weapon modding** (mount points + attachments)
- **Pluggable persistence** (save/load backends)
- **Pluggable networking** (multiplayer-ready abstractions)
- **Editor-first tooling** (Control Center, Definition Studio, wizards, content packs)

The system follows a deliberate split:

- **ScriptableObject definitions** for static/authored data (items, weapons, attachments, taxonomy, rules)
- **Runtime instances** for dynamic state (item stacks, placed items, weapon instances, mounted attachments, inventories)

---

## Packages

These packages are designed to be used together, but can be adopted incrementally.

- **com.zoa.foundation**
  - Core primitives (IDs, grids, registries, events)
  - Plugin integration points (networking/persistence adapters)

- **com.zoa.inventory**
  - Inventory runtime (instances, stacks, placement) + rules/constraints
  - Supports multiple shapes via definition-driven configuration (grid/bag/matrix)

- **com.zoa.weaponmodding**
  - Weapon runtime instances + attachment graphs
  - Weapon taxonomy definitions (sets/manufacturers/families/classes/calibers/models)

- **com.zoa.equipment**
  - Equipment containers and equipment slots
  - Authoring + tools (Control Center, Definition Studio, Weapon Preset wizard, content packs)
  - Runtime UI helpers and demo sample workflows

- **com.zoa.persistence**
  - Save/load orchestration and pluggable save backends
  - Default local filesystem backend, plus optional database-oriented backends

---

## Key capabilities

### Inventory and equipment

- Multiple inventory “shapes” (grid/bag/matrix) via **definition-driven configuration**
- Stack rules (max stack size) and weight constraints
- Equipment slots with filters/constraints (tags, slot constraints, item-type constraints)
- Container items (e.g., backpacks) with their own internal inventory state

### Weapon modding

- Weapon definitions define **mount points** (static authoring)
- Weapon instances store **installed attachments** (dynamic runtime state)
- Attachments can provide additional mount points (nested graphs)
- Taxonomy supports:
  - **Weapon Set** → **Manufacturer** → **Family**
  - **Class** (pistol/AR/etc.) and **Caliber**
  - **Weapon Model** (ties taxonomy together)
  - **Weapon Presets** (spawnable/loadout-ready configurations)

### UI and tools

- **Control Center**: unified editor hub for debugging and integration tasks
- **Definition Studio**: browse/create definitions and manage weapon taxonomy
- **Create Weapon Preset** wizard: generate preset prefabs + definitions (with attachment/mount-point heuristics)
- **Runtime Weapon Modding Inspector**: Tarkov-style inspection/modding panel you can open from inventory UI
- **Content Pack Installer**: install curated weapon sets and presets by genre/country (optional feature packs)
- **Project Configurator**: bootstrap any scene (player + inventories + loot containers + UI) without generating the full demo
- **UI Theme Manager**: apply and preview runtime UI themes, and install optional Theme Packs (Survival/Fantasy/Sci-Fi/Horror)

### Multiplayer-ready

- Multiplayer designed into ZOA.Foundation via **pluggable networking abstractions**
- Out-of-the-box adapters for:
  - **Netick**
  - **Netcode for GameObjects (NGO)**

### Persistence

- Pluggable save backend architecture
- Default: **Local filesystem** backend
- Optional: database backends (e.g., **SQLite**, **MySQL**, **Redis**) for server-authoritative workflows

---

## Demos, samples, and content packs

ZOA uses Unity’s **Samples** workflow so demo content is optional and removable.

- The **Equipment Demo** sample includes demo definitions, demo UI prefabs, and a demo scene generator.
- **Content Packs** can be installed to add curated weapon sets for specific genres without cluttering your base project.

---

## License and support

This documentation describes the current feature set and intended integration patterns. Package licensing/support is defined by your distribution channel.
