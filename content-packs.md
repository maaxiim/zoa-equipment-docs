# Content Packs

ZOA supports optional **Content Packs** to deliver curated weapon sets (and broader equipment libraries) for specific genres without forcing every project to carry every definition.

This is especially important when you want:

- A WWII project to install WWII weapons only
- A Western project to install Western weapons only
- A sci‑fi project to install sci‑fi weapons only
- A Cthulhu Mythos project to install 1920s/occult content only
- An Ancient Rome project to install ancient weapons only

---

## What is a content pack?

A content pack is a bundle of authored content that typically includes:

- One or more **WeaponSetDefinition** assets
- Taxonomy definitions:
  - manufacturers
  - families
  - classes
  - calibers
  - models
- Item/weapon/attachment definitions:
  - `WeaponDefinition` (weapons)
  - `AttachmentDefinition` (attachments)
  - additional `ItemDefinition` assets (ammo, consumables, etc.) when relevant
- Optional prefabs:
  - simple “block” prefabs (for prototyping)
  - high quality prefabs (if licensed for distribution)
- Optional icons/silhouettes (or icon-prefab references for Icon Studio)

---

## Packaging options

### Option A: Unity Samples (recommended baseline)

Ship each content pack as a Sample under the relevant package, e.g.:

- `com.zoa.weaponmodding/Samples~/WeaponPacks/WWII`
- `com.zoa.weaponmodding/Samples~/WeaponPacks/SciFi`

Pros:

- Simple to distribute and consume
- Teams import only what they want
- Content lives in `Assets/` and can be modified

Cons:

- Imported content becomes part of the project repo (which is usually fine)

### Option B: Separate UPM packages (recommended for large libraries)

Ship packs as their own packages:

- `com.zoa.content.weapons.ww2`
- `com.zoa.content.weapons.scifi`

Pros:

- Install via Package Manager without copying into Assets
- Better for very large libraries and shared content repos

Cons:

- Requires careful asset referencing rules (especially for build-time inclusion)
- Teams must treat package content as read-only

### Option C: “Installers” / definition generators

Ship a small editor script that generates definitions into the project (and optionally triggers Icon Studio).

Pros:

- Schema changes can be handled programmatically
- Minimal risk of distributing stale `.asset` data

Cons:

- Harder to diff/review content as “data”
- Must be tested as schema evolves

---

## Installing a content pack (recommended flow)

1. Import/install the pack (Sample or package).
2. Ensure definitions are located in a folder that your `GameDatabase` builder includes.
3. Rebuild the `GameDatabase`:
   - via Control Center, or
   - via the Foundation menu tools.
4. (Optional) Generate icons/silhouettes:
   - assign icon prefabs
   - run Icon Studio in batch mode
5. Validate in the demo:
   - spawn the new weapons/attachments
   - install attachments and verify mount compatibility

---

## Default genre pack catalog

The catalog below is the recommended “out of the box” set. Each pack is a **separate install** so projects only import what they need.

> Note on naming: if you publish packs publicly, avoid trademarked names unless you have rights. Internally, studios often use historical names. The Xenotek example is fictional and safe for distribution.

### Sci‑Fi: Xenotek Striker Series

**Weapon set:** `Xenotek Striker`

Manufacturer: `Xenotek`  
Family: `Striker Series`

Models:

- XR‑2 Peregrine (Pistol)
- XR‑3 Subjugator (SMG / Carbine)
- XR‑5 Striker (Assault Rifle)
- XR‑6 Striker (Shotgun)
- XR‑9 Heavy Support (Support weapon)
- XR‑12 Striker Anti‑Material
- XR‑15 Striker Phantom (Precision rifle / sniper)

Baseline attachments:

- Reflex optic, holographic optic, 4× scope
- Suppressor, compensator
- Vertical grip, angled grip
- Standard magazine, extended magazine, drum magazine (for heavy support)
- Rail adapters that provide nested mount points

### Modern tactical

**Weapon set:** `Modern Tactical`

Suggested families (generic naming):

- 5.56 Carbine Platform
- 7.62 Battle Rifle Platform
- 9mm SMG Platform
- Precision Rifle Platform
- Sidearm Platform

Attachments:

- Optics (micro, holo, magnifier, scope)
- Lights/lasers
- Suppressors/compensators
- Grips
- Magazines (standard/extended)
- Stocks (folding/adjustable)

### WWII

**Weapon set:** `WWII`

Suggested sub‑sets (optional):

- `WWII Allied`
- `WWII Axis`
- `WWII Soviet`

Example content (historical names shown for clarity):

- Rifles: M1 Garand, Kar98k, Mosin–Nagant, Lee‑Enfield, Springfield
- SMGs: Thompson, MP40, PPSh‑41, Sten
- Sidearms: M1911, Luger P08, Walther P38, Tokarev TT‑33
- Support: BAR, Bren, MG34/MG42, DP‑27
- Shotguns (theatre-dependent)

Attachments (period appropriate):

- Minimal; focus on iron sights and magazines/ammo variants

### WWI

**Weapon set:** `WWI`

Example content:

- Bolt‑action rifles (period variants)
- Early SMGs and trench weapons
- Sidearms (period variants)

Attachments:

- Minimal (historically accurate)

### Western

**Weapon set:** `Western`

Example content:

- Single‑action revolver
- Lever‑action rifle
- Double‑barrel shotgun
- “Pocket pistol” / derringer
- Hunting rifle (late‑period)

Attachments:

- Minimal (scopes optional for hunting rifles)

### Ancient Rome / ancient

**Weapon set:** `Ancient Rome`

Example content:

- Gladius / spatha
- Pilum / javelins
- Scutum (shield)
- Pugio (dagger)
- Bows and slings (auxiliary)
- Siege tools (ballista) if desired

Attachments:

- None (but you can model “attachments” as gear modifiers, runes, or durability upgrades)

### Medieval / fantasy

**Weapon set:** `Medieval Fantasy`

Example content:

- Longsword, arming sword, greatsword
- Axe/war axe
- Bow/crossbow
- Mace/hammer
- Staff/wand

Attachments/mods (optional):

- Rune sockets (mount points) for magical modifiers
- Enchantments as attachments (e.g., “Flame Rune”, “Frost Rune”)

### Cthulhu Mythos / 1920s

**Weapon set:** `Mythos 1920s`

Example content:

- Period firearms (pistols, shotguns, hunting rifles, SMGs)
- Occult implements (ritual dagger, warding items)
- “Sanity” consumables (optional, if your game uses them)

Attachments:

- Minimal firearms attachments
- Occult “charms” as modifiers/attachments

### Post‑apocalyptic

**Weapon set:** `Post‑Apocalypse`

Example content:

- Improvised pipe weapons
- Scrap shotguns
- Salvaged modern rifles (generic variants)
- Melee weapons (machete, crowbar, etc.)

Attachments:

- Mixed; improvisation-focused modifiers (tape, scrap rails, jury‑rigged optics)

---

## Next step

For a practical authoring walkthrough, see:

- **Tutorials → Create a Weapon Set and Taxonomy (Xenotek Striker)**
