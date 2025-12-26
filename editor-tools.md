# Editor Tools

ZOA ships with editor tooling intended to remove most of the “glue” work normally required to stand up an inventory/equipment/weapons pipeline.

The tools are designed around a single principle: **author definitions as ScriptableObjects**, then **build a runtime database** used by inventory/equipment/weapon instances at runtime.

---

## ZOA Equipment Control Center (UITK)

Open via:

- **Tools → ZOA → Equipment → Control Center (UITK)**

The Control Center is the unified window for:

- Demo generation (scene, UI prefabs, baseline definitions)
- Runtime inspection (inventories, items, weapons, attachments)
- Tooling configuration (networking/persistence plugins)
- Icon Studio (rendered icons/silhouettes)

### Typical tabs/pages

The specific page set may evolve, but conceptually the Control Center groups features into:

- **Demos**
  - Create/update demo definitions
  - Create/update demo UI prefabs
  - Generate/open demo scenes
- **Definitions**
  - Shortcuts into Definition Studio and/or database rebuild
- **Inventories / Equipment**
  - Runtime inspection of active inventories and equipment containers
  - Quick actions for add/remove/move operations (debug-only)
- **Weapon Modding**
  - Runtime weapon instance inspection (mount graph, installed attachments)
- **Icons**
  - Icon Studio workflows (render icons and silhouettes from prefabs)
- **Settings**
  - Plugin selection (persistence backend, networking adapter)
  - Paths for generated assets (demo content and icon output)

> Tip: When the window is open in Play Mode, it can act as a “live operations console” for debugging inventory placement, constraints, and weapon attachment graphs.

---

## Definition Studio (UITK)

Open via:

- **Tools → ZOA → Equipment → Authoring → Definition Studio**

Definition Studio is the primary authoring UI for all definitions used by ZOA packages, including:

- Item definitions (base inventory items)
- Equipment slot definitions / container definitions
- Weapon modding definitions (attachments, mount point types, etc.)
- Weapon taxonomy definitions (weapon sets, manufacturers, families, classes, calibers, models)
- Weapon definitions (an item definition with mount points)

### Weapon taxonomy workflow

The weapon taxonomy workflow is designed to keep authored data coherent:

1. Create a **Weapon Set**
2. Create one or more **Manufacturers**
3. Create **Families**, **Classes**, **Calibers**
4. Create **Models** (ties together manufacturer + family + class + caliber)
5. Create **Weapon Definitions** (actual item definitions that reference a model and define mount points)

See: **Tutorials → Create a Weapon Set and Taxonomy (Xenotek Striker)**.

---

## Icon Studio

Icon Studio is integrated into the Control Center and supports:

- Rendering **item icons** from 3D prefabs
- Rendering **silhouettes** for inventory placement (grid/bag previews)
- Optional post-processing (cropping, padding, background, outlines/shadows depending on pipeline)

### Typical workflow

1. Ensure your definition has an **icon prefab** assigned (e.g., `ItemDefinition.iconPrefab` / `WeaponDefinition.iconPrefab`).
2. Open the Control Center → **Icons**.
3. Select definitions to process.
4. Render icons/silhouettes to generated textures.
5. Apply results back onto the definitions.

See: **Tutorials → Generate Icons with Icon Studio**.

---

## Demo wizards

If you import the demo sample (recommended), you get menu items under:

- **Tools → ZOA → Equipment → Demos → ...**

These wizards generate:

- Demo definitions
- Demo UI prefabs (inventory UI + debug HUD)
- Demo scene environment objects (camera, light, terrain) and a player controller

---

## Plugin manager (networking and persistence)

ZOA is built to be **host-project friendly**, meaning it should integrate with a team’s existing networking or persistence stack.

From the Control Center settings you can:

- Select the active **Networking Adapter** (e.g., Netick vs Netcode for GameObjects)
- Select the active **Save Backend** (e.g., local file vs database backend)
- Optionally install/remove **content packs** (genre weapon sets) if configured for your distribution

See: **Networking** and **Persistence** for details.
