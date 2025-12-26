# Install Genre Weapon Packs

This tutorial explains how to structure and install **genre weapon sets** as optional content packs so teams don’t inherit definitions they will never use.

The design goal:

- A WWII team installs WWII packs only.
- A Western team installs Western packs only.
- A Sci‑fi team installs Sci‑fi packs only.

---

## The core unit: Weapon Set

A genre pack should always have a clear “root”:

- One **WeaponSetDefinition** per pack (or a small number of sets if required)
- Everything in the pack points back to that set:
  - manufacturers
  - families
  - classes
  - calibers
  - models
  - weapon definitions
  - attachments

This makes it easy to:

- filter in Definition Studio
- export/migrate the pack
- validate that links remain consistent

---

## Recommended pack structure (in Assets)

If a pack is imported into `Assets/`, use a structure like:

- `Assets/ZOA/ContentPacks/Weapons/SciFi_XenotekStriker/`
  - `Definitions/`
    - `WeaponSet.asset`
    - `Manufacturers/`
    - `Families/`
    - `Classes/`
    - `Calibers/`
    - `Models/`
    - `Weapons/`
    - `Attachments/`
  - `Prefabs/` (optional)
  - `Icons/` (optional, or generated via Icon Studio)

---

## Distribution option A: Sample-based packs

This is the best “first implementation” because it avoids special build-time inclusion rules.

Where it lives:

- `com.zoa.weaponmodding/Samples~/WeaponPacks/SciFi_XenotekStriker/…`

How a team installs it:

1. Package Manager → select the package → Samples
2. Import the desired weapon pack sample
3. Rebuild the `GameDatabase`

How a team removes it:

- Delete the imported folder under `Assets/`

---

## Distribution option B: Separate UPM packages

This is best when:

- packs are very large
- you maintain them in separate repos
- you want to version content independently of code

Naming convention:

- `com.zoa.content.weapons.scifi-xenotek`
- `com.zoa.content.weapons.ww2-allies`
- `com.zoa.content.weapons.ancient-rome`

Install via Package Manager (git URL or registry).

You must ensure your database builder includes package assets, or that the pack installs into Assets during build/prebuild.

---

## Installing a pack into a project

Regardless of distribution method:

1. Install/import the pack
2. Rebuild your `GameDatabase`
3. Run Icon Studio if icons/silhouettes are missing
4. Validate in the demo (spawn items and attach mods)

---

## Pack catalog recommendations

See **Content Packs** for a suggested catalog (WWI/WWII/Western/Sci‑fi/etc.).

---

## Next step

Once your packs are structured, you can:

- Automate pack installation inside your studio templates
- Generate icons in CI (Icon Studio batch mode)
- Publish packs as separate UPM packages per genre
