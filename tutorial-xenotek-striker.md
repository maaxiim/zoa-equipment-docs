# 🚀 Tutorial: Xenotek “Striker” Series

This tutorial walks you through creating a complete weapon taxonomy using the built-in Definition Studio.

You will create a fictional manufacturer **Xenotek** and a full **Striker** weapon series:

- XR‑2 Peregrine (Pistol)
- XR‑3 Subjugator
- XR‑5 Striker (Assault Rifle)
- XR‑6 Striker (Shotgun)
- XR‑9 Heavy Support
- XR‑12 Striker Anti‑Material
- XR‑15 Striker Phantom (Long-range precision / sniper)

---

## Prerequisites

- Unity 6000.3.x (validated on 6000.3.2f1)
- ZOA packages installed
- Demo sample imported (recommended)
- You can open:
  - **Tools → ZOA → Equipment → Authoring → Definition Studio**

---

## Step 0: Choose an asset folder structure

Create a folder structure in your project (example):

- `Assets/ZOA/Definitions/WeaponSets/XenotekStriker/`
  - `00_Set/`
  - `01_Manufacturers/`
  - `02_Families/`
  - `03_Classes/`
  - `04_Calibers/`
  - `05_Models/`

This keeps taxonomy content isolated and makes it easy to package later as a content pack.

---

## Step 1: Create the Weapon Set

In Definition Studio:

1. Select **Create → Weapon Set**
2. Set:
   - **Name**: `Xenotek Striker`
   - **Description**: “Sci‑fi striker platform weapons and attachments.”
3. Save the asset into `00_Set/`

The weapon set becomes the “root” for all taxonomy elements in this pack.

---

## Step 2: Create the Manufacturer (Xenotek)

1. Select **Create → Manufacturer**
2. Set:
   - **Name**: `Xenotek`
   - **Owning Set**: `Xenotek Striker`
   - **Description**: “Xenotek Arms division — striker platform weapons.”
3. Save into `01_Manufacturers/`

> Best practice: keep manufacturer naming stable; it becomes part of how players will search and filter your library.

---

## Step 3: Create the Family (Striker Series)

1. Select **Create → Family**
2. Set:
   - **Name**: `Striker Series`
   - **Owning Set**: `Xenotek Striker`
   - **Description**: “Modular striker series platform.”
3. Save into `02_Families/`

A family is typically a “platform” line (e.g., AR-15, AK, Striker Series).

---

## Step 4: Create weapon classes

Weapon classes should align with inventory UX. A class typically defines a default inventory footprint and common tags.

Create the following classes (Create → Weapon Class):

| Class | Suggested footprint | Notes |
|------|----------------------|------|
| Pistol | 2×1 | Sidearm |
| SMG / Carbine | 3×2 | Compact primary |
| Assault Rifle | 4×2 | Standard primary |
| Shotgun | 4×2 | Similar footprint to AR |
| Heavy Support | 5×3 | LMG / support |
| Anti‑Material | 6×2 | Heavy long gun |
| Precision Rifle | 6×2 | Sniper / DMR |

For each class:

- **Owning Set**: `Xenotek Striker`
- **Default Footprint**: set to the suggested size
- **Description**: short description (used in editor browsing)

Save into `03_Classes/`.

> Tip: Keep footprints conservative for demo purposes. You can always tune the footprint later without changing taxonomy.

---

## Step 5: Create calibers

For sci‑fi, you may choose fictional calibers (energy cells) or realistic analogs. For this tutorial we’ll use “realistic analog” calibers so they remain familiar:

Create → Weapon Caliber:

- `9×19mm`
- `5.56×45mm`
- `12 Gauge`
- `7.62×51mm`
- `.50 BMG`

For each:

- **Owning Set**: `Xenotek Striker`
- **Metric Caliber**: enter a string (e.g., `9x19`, `5.56x45`, `12g`, `7.62x51`, `12.7x99`)
- Optional tags like `caliber:9mm`

Save into `04_Calibers/`.

---

## Step 6: Create models (XR series)

A model ties the taxonomy together.

Create → Weapon Model:

### XR‑2 Peregrine (Pistol)

- **Owning Set**: `Xenotek Striker`
- **Manufacturer**: `Xenotek`
- **Family**: `Striker Series`
- **Class**: `Pistol`
- **Caliber**: `9×19mm`
- **Model Code**: `XR-2`
- **Model Name**: `Peregrine`

### XR‑3 Subjugator

Pick class/caliber appropriate to your design; for example:

- Class: `SMG / Carbine`
- Caliber: `9×19mm` (or `5.56×45mm` if you want a carbine)

### XR‑5 Striker (Assault Rifle)

- Class: `Assault Rifle`
- Caliber: `5.56×45mm`

### XR‑6 Striker (Shotgun)

- Class: `Shotgun`
- Caliber: `12 Gauge`

### XR‑9 Heavy Support

- Class: `Heavy Support`
- Caliber: `7.62×51mm`

### XR‑12 Striker Anti‑Material

- Class: `Anti‑Material`
- Caliber: `.50 BMG`

### XR‑15 Striker Phantom

- Class: `Precision Rifle`
- Caliber: `7.62×51mm` (or `.50 BMG` depending on role)

Save models into `05_Models/`.

---

## Step 7: Validate taxonomy coherence

Before creating actual weapons:

- Confirm every taxonomy asset has **Owning Set = Xenotek Striker**
- Confirm each model references the correct manufacturer/family/class/caliber
- Confirm class footprints align with your intended inventory UX

---

## Next steps

You now have a complete taxonomy.

Continue with:

- [Create Weapon Definitions](tutorial-weapon-definitions.md) (fill in attachments, mount points, calibers)
- [Create Weapon Presets](weapon-preset-wizard.md) (spawnable prefab variants + default attachments)
- [Runtime Weapon Modding Inspector](weapon-modding-inspector.md)
- [Generate Icons with Icon Studio](tutorial-icon-studio.md)