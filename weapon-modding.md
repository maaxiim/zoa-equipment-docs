# Weapon Modding

ZOA Weapon Modding provides a definition-driven system for:

- Authoring **weapons** and **attachments** as ScriptableObjects
- Defining **mount points** and **compatibility rules**
- Managing **runtime weapon instances** (installed attachments, state)
- Persisting and networking weapon state through pluggable systems

---

## Conceptual model

### Static authoring (definitions)

Definitions are ScriptableObjects that represent “what something is”:

- **WeaponDefinition**: a weapon item, including its mount points
- **AttachmentDefinition**: an attachable item, potentially providing additional mount points
- **Mount point metadata**: how/where an attachment can be installed

Separately, ZOA supports a **weapon taxonomy** (also ScriptableObjects) to keep large weapon libraries organized and consistent.

### Dynamic state (runtime instances)

Runtime instances represent “what exists right now”:

- **WeaponInstance**: a specific weapon the player owns
- Installed attachments are stored as runtime state, not on the definition
- Instances are what get saved/loaded and replicated over the network

---

## Weapon taxonomy definitions

The taxonomy system is optional but strongly recommended for any non-trivial project. It allows you to build a structured weapon library that can span multiple manufacturers and series while remaining searchable and consistent.

### Core taxonomy types

- **Weapon Set**
  - Top-level grouping for a genre/setting/faction (e.g., “Xenotek Striker Series”, “WWII Allied”, “Ancient Rome”)
- **Weapon Manufacturer**
  - Brand/producer (e.g., “Xenotek”, “Springfield Armory”)
- **Weapon Family**
  - Series/platform grouping (e.g., “Striker”, “AR-15”, “AK”, “Mauser 98”)
- **Weapon Class**
  - Broad type (pistol, shotgun, assault rifle)
  - Typically provides defaults like inventory footprint and tags
- **Weapon Caliber**
  - Ammunition/caliber identity (e.g., 9×19mm, 5.56×45mm)
  - Typically provides tags used by compatibility or ammo systems
- **Weapon Model**
  - A specific model tying taxonomy together:
    - Manufacturer + family + class + caliber
    - Optional icon/prefab metadata for faster authoring

### Why a taxonomy?

A taxonomy enables:

- Consistent naming and classification
- Shared defaults (e.g., footprint sizes per class)
- “Content packs” by genre (install a weapon set without dragging unrelated definitions into your project)
- Better editor UX for large libraries (filters, selectors, search)

---

## Weapon definitions

A **WeaponDefinition** is the actual item definition that can exist in an inventory. It is an inventory ItemDefinition plus additional weapon metadata.

Common fields include:

- Display name, description, tags
- Icon/silhouette/prefab references (for UI + Icon Studio)
- Link to a **WeaponModelDefinition**
- A list of **root mount points** (e.g., optic, barrel, underbarrel)

---

## Attachment definitions

Attachments are inventory items that can be installed into a mount point.

Attachment definitions typically define:

- Which mount point types/tags they can attach to
- Optional mount points that the attachment provides (e.g., an optic rail that enables mounting optics)

This enables nested attachment graphs:

- Weapon → Rail → Optic
- Weapon → Handguard → Foregrip + Laser

---

## Authoring workflows

### Definition Studio

The recommended path is:

- **Tools → ZOA → Equipment → Authoring → Definition Studio**

Definition Studio provides:

- Browsing, filtering, and creating all weapon/taxonomy definitions
- Weapon set/manufacturer/family/model workflows
- Validation that referenced definitions belong to the same weapon set (where applicable)

### Manual asset creation (advanced)

All definitions also expose CreateAssetMenu entries (useful for power users), but the Studio reduces error-prone manual linking.

---

## Runtime inspection and debugging

### Control Center

Open:

- **Tools → ZOA → Equipment → Control Center (UITK)**

Use the **Weapon Modding** page/tab to inspect:

- Weapon instances in the scene
- Installed attachments and mount graph
- Compatibility/constraint failures

### Debug HUD (demo)

The demo HUD is intended for rapid iteration:

- Spawn weapons/attachments
- Install/uninstall attachments
- Observe how inventory visuals respond (icons, silhouettes, stack indicators)

---

## Persistence and networking

Weapon instance state is designed to be:

- **Persisted** via ZOA Persistence (SaveRoot / weapon instance serialization)
- **Replicated** via ZOA Foundation networking abstractions and the selected networking adapter

See:

- **Persistence** for save/load backend configuration
- **Networking** for adapter selection and integration constraints
