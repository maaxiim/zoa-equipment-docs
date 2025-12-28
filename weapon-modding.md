# 🔧 ZOA.WeaponModding

ZOA’s weapon modding system provides a data-driven way to build Tarkov-style weapons:

- Weapons are made of **base models** plus **attachments**
- Attachments are installed into named **mount points**
- Compatibility is defined by the weapon + mount + attachment definitions

ZOA separates **definition data** (ScriptableObjects) from **runtime state** (instances). This keeps authoring workflows fast while still being multiplayer- and persistence-ready.

## Core concepts

### Weapon sets
A **Weapon Set** groups weapon-related definitions that belong together (e.g., “Sci-Fi Pack”, “WWII Pack”, “Ancient Japan”).

Weapon sets are also the primary unit for:

- Content pack installation
- Suggested output folders in wizards
- Scoped browsing/filtering in Definition Studio

### Manufacturers, families, and models
ZOA supports a taxonomy that lets you define weapons at different levels:

- **Manufacturer**: brand / faction / foundry (e.g., *Xenotek*)
- **Family / series**: a common platform (e.g., *Striker Series*)
- **Weapon model**: the base weapon definition (e.g., *XR-5 Striker*)

This taxonomy is primarily an authoring feature: it helps you keep large libraries navigable.

### Mount points
A mount point is a named slot on a weapon model that can accept attachments.

Common examples:

- `TopRail`
- `BottomRail`
- `Muzzle`
- `Optic`
- `Stock`
- `Magazine`

Mount points are represented in two places:

- **Definition-time**: mount point metadata (names, compatibility tags, UI hints)
- **Prefab-time**: transforms/markers on the weapon prefab that represent the physical location

### Attachments
An attachment is an item that can be mounted into a mount point, such as:

- sights
- foregrips
- suppressors
- magazines
- lasers / lights

Compatibility can be defined using tags (e.g., “PicatinnyRail”, “Muzzle_556”) or more specific rules depending on your project.

### Weapon presets
A **Weapon Preset** is a *spawnable configuration* of a weapon model:

- A prefab (often a variant) that represents the model
- Optional default attachments already installed
- A definition asset describing the preset

Presets are the recommended unit for:

- Spawning weapons in demos and content packs
- Generating icons consistently (the icon tool renders the preset prefab)

See: [Create Weapon Presets](weapon-preset-wizard.md)

## Authoring tools

### Definition Studio
Menu: **Tools → ZOA → Equipment → Authoring → Definition Studio**

Use this to create and browse the taxonomy (weapon sets, manufacturers, families, models, attachments, etc.).

### Create Weapon Preset wizard
Menu: **Tools → ZOA → Weapon Modding → Create Weapon Preset…**

This wizard:

- Prefills a sensible output folder based on the weapon set/model
- Auto-detects mount points using prefab traversal and heuristics
- Can auto-install selected attachments
- Generates a prefab asset and a preset definition

See: [Create Weapon Presets](weapon-preset-wizard.md)

## Runtime systems

### Weapon instances
At runtime, weapons become **instances**:

- the weapon item instance
- the set of installed attachment instances
- mount point state

The runtime layer is responsible for:

- Validating install/detach operations
- Updating persistence state
- Broadcasting changes for UI refresh

### WeaponInstanceService
The weapon modding flow is typically mediated by a **WeaponInstanceService**.

Responsibilities include:

- Creating or retrieving a `WeaponInstance` for a given weapon `ItemInstance`
- Installing attachments from an inventory into a mount point
- Detaching attachments back into an inventory
- Raising a state change event so UI can update

### Runtime Weapon Modding Inspector
ZOA includes a runtime inspector UI that can render a weapon preview and show mount point UI.

See: [Runtime Weapon Modding Inspector](weapon-modding-inspector.md)

## Multiplayer and persistence

ZOA is designed to work in multiplayer and to persist weapon configurations:

- The weapon’s installed attachments are serializable state.
- In multiplayer, the **authoritative side** (server/host) should perform the install/detach and replicate the resulting state.

See:

- [Networking](networking.md)
- [Persistence](persistence.md)