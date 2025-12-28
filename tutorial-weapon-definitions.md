# 🧬 Tutorial: Weapon Definitions

This tutorial continues from **Create a Weapon Set and Taxonomy (Xenotek Striker)**.

You will turn taxonomy into playable content by creating:

- `WeaponDefinition` assets for XR‑series weapons
- Root mount points (optic, barrel, underbarrel, magazine, etc.)
- Attachment definitions that install into those mount points

---

## Prerequisites

- Xenotek taxonomy created (weapon set, manufacturer, family, classes, calibers, models)
- Demo scene imported (recommended)
- You can open:
  - **Tools → ZOA → Equipment → Authoring → Definition Studio**
  - **Tools → ZOA → Equipment → Control Center (UITK)**

---

## Step 0: Create a definitions folder for playable items

Example folder layout:

- `Assets/ZOA/Definitions/WeaponSets/XenotekStriker/`
  - `10_Weapons/`
  - `20_Attachments/`
  - `30_IconPrefabs/` (optional)

---

## Step 1: Create a WeaponDefinition (XR‑5 Striker)

In Definition Studio:

1. Select **Create → Weapon Definition**
2. Set:
   - **Name**: `XR-5 Striker`
   - **Weapon Model**: `XR‑5 Striker` (the model you created in the taxonomy tutorial)
   - **Inventory footprint**: either:
     - accept class default footprint (if your tooling applies it), or
     - set explicitly on the weapon item definition
   - **Tags** (optional but recommended):
     - `manufacturer:xenotek`
     - `family:striker`
     - `class:assault-rifle`
3. Assign a prefab to **Icon Prefab** if you want Icon Studio to render the weapon icon later.
4. Save into `10_Weapons/`.

Repeat for other XR models as needed (XR‑2, XR‑6, XR‑15, etc.).

---

## Step 2: Define root mount points

A weapon definition typically includes a list of “root” mount points.

Common root mount points for modern/sci‑fi weapons:

- `Optic`
- `Barrel` (muzzle)
- `Underbarrel`
- `Magazine`
- `Stock`
- `SideRail` / `Accessory`

For each mount point you define:

- Give it a stable name (used for UI and debugging)
- Define the compatibility rule:
  - by mount point “type”, “tag”, or “allowed attachment list” (depending on your configuration)
- (Optional) Provide a transform/bone path if you are attaching 3D prefabs onto the runtime weapon model

> Tip: Keep mount point naming consistent across your weapon library. This makes it much easier to write UI and content packs.

---

## Step 3: Create AttachmentDefinitions

Create a few baseline attachments:

### A) Xenotek Reflex Optic

- Display name: `Xenotek Reflex Optic`
- Allowed mount: `Optic`
- Icon prefab: `XenotekReflexOptic_IconPrefab` (optional)

### B) Xenotek Suppressor

- Display name: `Xenotek Suppressor`
- Allowed mount: `Barrel`

### C) Xenotek Vertical Grip

- Display name: `Xenotek Vertical Grip`
- Allowed mount: `Underbarrel`

### D) Xenotek Extended Magazine

- Display name: `Xenotek Extended Magazine`
- Allowed mount: `Magazine`

Save into `20_Attachments/`.

---

## Step 4: Nested mount points (optional)

To demonstrate nested graphs, create an attachment that itself provides mount points.

Example: **Xenotek Rail Adapter**

- Allowed mount: `SideRail`
- Provides child mount points:
  - `Optic` (if you want to attach optics onto the rail)
  - `Accessory` (for lights/lasers)

This enables runtime graphs like:

- XR‑5 Striker → Rail Adapter → Reflex Optic
- XR‑5 Striker → Rail Adapter → Laser Module

---

## Step 5: Rebuild the GameDatabase

Once you create new definitions, rebuild the database so runtime systems can resolve IDs.

Depending on your tooling setup, you can do this via:

- Control Center (recommended), or
- Foundation menu tools for database building

Ensure your new definitions are included.

---

## Step 6: Validate in the demo

In the demo scene:

1. Spawn the XR‑5 Striker weapon into the player inventory (debug HUD).
2. Spawn the attachments.
3. Drag/drop or click-install attachments into the weapon’s mount points.
4. Verify:
   - mount compatibility rules are enforced
   - nested mount points work (if created)
   - weapon state persists in runtime instance data

---

## Notes on visuals

If you want the weapon icon to reflect installed attachments, you have options:

- Keep icons static and show attachment state via overlays
- Generate icon variants for key configurations
- Use Icon Studio to dynamically generate icons for a weapon configuration (advanced)

The next tutorial covers the Icon Studio workflow.

---

## Next step

Continue with:

- **Tutorials → Generate Icons with Icon Studio**

## Next steps

- [Create Weapon Presets](weapon-preset-wizard.md) (generate spawnable preset prefabs + preset definitions)
- [Runtime Weapon Modding Inspector](weapon-modding-inspector.md) (test mount compatibility and attachment workflows)
- [Generate Icons with Icon Studio](tutorial-icon-studio.md)