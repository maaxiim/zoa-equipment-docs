# Tutorials

This section provides end-to-end walkthroughs that combine multiple ZOA packages and tools.

All tutorials assume you have:

- Imported the **Equipment Demo** sample
- Opened the **Control Center**
- Verified input/UI works in the demo scene

If you are starting from scratch, begin with **Getting Started**.

---

## Tutorial list

### 1) Create a Weapon Set and Taxonomy (Xenotek Striker)

Build a complete weapon taxonomy from a fictional manufacturer:

- Weapon set
- Manufacturer
- Family
- Classes, calibers
- Models (XR‑2 → XR‑15)

This gives you a structured library you can later expand with additional manufacturers and series.

### 2) Create Weapon Definitions and Attachments

Turn taxonomy into playable content:

- Create `WeaponDefinition` assets that reference models
- Define root mount points (optic, barrel, underbarrel, magazine, etc.)
- Create attachment definitions and install/uninstall at runtime

### 3) Generate Icons with Icon Studio

Produce consistent icons and silhouettes:

- Configure icon prefabs on definitions
- Batch render icons
- Generate silhouettes for grid placement previews
- Apply results back to definitions

### 4) Install Genre Weapon Packs

Package your weapon libraries so projects install only what they need:

- Sample-based packs
- Separate UPM package packs
- Definition generator installers
