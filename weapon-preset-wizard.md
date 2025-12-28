# 🏭 Weapon Preset Wizard

The **Create Weapon Preset** wizard generates a *ready-to-use* weapon preset (definitions + prefabs) from an existing weapon model, optionally installing attachments and auto-detecting mount points.

A preset is useful when you want:

- A “spawnable” weapon that already includes a chosen set of attachments
- A consistent prefab for **icon generation** and inventory previews
- A deterministic starting point for runtime weapon modding (players can remove/replace attachments)

## Where to find it

In Unity:

- **Tools → ZOA → Weapon Modding → Create Weapon Preset…**

## What the wizard creates

The wizard produces (at minimum):

- A **weapon preset prefab** saved as an asset
- A **Weapon Preset Definition** that references the prefab and its base weapon model

Depending on your selections, it may also:

- Install chosen attachments into detected mount points
- Generate mount point data (or update the weapon’s mount point metadata)
- Prepare assets used by the Icon Studio (preview prefab references)

> Exact asset types can vary based on which definition schema modules you have installed.

## Wizard workflow

### 1) Select the weapon set and/or weapon model

- Selecting a **Weapon Set** should constrain the list of **Weapon Models**.
- Selecting a **Weapon Model** should auto-select the set that owns it.

This keeps large projects manageable.

### 2) Confirm the base prefab

Most weapon model definitions point at a “base prefab” that represents the unmodified weapon.

- If your weapon model does **not** have a prefab reference, add it first in the model definition.

### 3) Choose attachments to include (optional)

Add attachments you want installed into the preset.

- The wizard will only attempt installation if it can find an appropriate mount point.
- Any attachments that cannot be placed will be reported in the generation log.

### 4) Mount point auto-detection and heuristics

To reduce setup time, the wizard can attempt to:

- Detect mount points by scanning transforms/components on the weapon prefab
- Infer mount point “type” using **name-based heuristics** (e.g., `muzzle`, `rail`, `optic`, `mag`, `grip`, `stock`)
- Infer likely mount points for selected attachments

These heuristics are designed to be *helpful by default* but should not be considered authoritative.

When you care about absolute correctness (shipping content), you should:

- Review mount points in the definition data
- Rename transforms to make intent obvious

### 5) Output folder (auto-suggested)

The wizard computes a suggested output folder using your selected weapon set/model.

- You can override the folder
- If the folder does not exist, the wizard creates it

This is especially useful when you maintain a large taxonomy of weapons grouped by set, manufacturer, and series.

### 6) Generate

Click **Generate Weapon Preset**.

The wizard will:

1. Build a temporary isolated prefab root (not a scene instance)
2. Install attachments into mount points
3. Save the final prefab and definitions as assets

## Common issues

### “Can’t save part of a Prefab instance as a Prefab”

This happens when the object you are trying to save is **not the root** of a prefab instance.

The wizard avoids this by operating on an isolated instantiated root and saving that as the prefab asset.

If you see this error in custom tooling, ensure you:

- Instantiate a new root GameObject for saving
- Or unpack the prefab instance before saving

### Mount points were not detected / attachments could not be installed

Typical causes:

- The weapon prefab has no clear mount point transforms
- Transform names are generic (e.g., `Empty (12)`)
- The selected attachments are not compatible with the weapon’s mount point constraints

Fix:

- Rename mount point transforms (e.g., `MP_Optic_TopRail`)
- Add mount point metadata/components to the prefab
- Validate your weapon family / mount point rules

## Next steps

- [Runtime Weapon Modding Inspector](weapon-modding-inspector.md)
- [Weapon Modding package overview](weapon-modding.md)
- [Icon Studio tutorial](tutorial-icon-studio.md)