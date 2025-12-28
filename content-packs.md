# 📦 Content Packs

Content packs are optional, installable “definition bundles” designed to keep your project clean.

A pack can include:

- Manufacturers
- Weapon sets / families / models / classes
- Attachments
- Weapon presets
- Demo prefabs (weapons, attachments, mount point templates)
- Icons and icon materials

Packs are installed using the **Content Pack Installer**.

- [Content Pack Installer](content-pack-installer.md)

## Why packs are separate

Different game genres require very different content. A WWII game should not ship with Sci-Fi lasers by default, and a sci-fi game should not ship with flintlocks.

By moving definitions into packs you can:

- Install only what your project needs
- Upgrade packs independently
- Maintain multiple “flavors” of content (e.g. `ModernWarfare_US_EU` vs `ModernWarfare_Russian`)

## Where packs come from

ZOA can load packs from multiple sources:

- **Samples** shipped with the packages (recommended starting point)
- Packs placed anywhere in your project (e.g. `Assets/ZOA/ContentPacks/<PackId>/`)

The installer will scan known locations and show all discovered packs.

## Included sample packs

The following packs are provided as **Samples** (they are not installed into your project until you install them via the installer):

### Genre packs

- Science Fiction
- Cosmic Horror
- Cyberpunk
- Dieselpunk
- Steampunk
- Fantasy
- Post-Apocalyptic
- Survival
- Western
- Pirates & Naval / Age of Sail

### Historical packs

- WWI
- WWII
- Ancient World (general)

### Region / culture focused packs

- Modern Warfare (generic)
- Modern Warfare — Russian
- Modern Warfare — US & EU
- Ancient Roman
- Ancient Chinese
- Ancient Japanese
- Ancient Mesopotamian

> These packs are “fully fleshed out” starter sets intended for prototyping and demos. Real projects usually replace or heavily customize them.

## Pack structure (high-level)

Packs are intentionally simple:

- A **manifest** file (JSON) describing the pack
- A set of **definition assets** (ScriptableObjects)
- Optional prefabs, icons, demo scenes, etc

If you are authoring your own packs, start by copying an existing sample pack and editing the JSON manifest + assets.

## Validation rules

The installer validates packs before installing. Common checks include:

- Required manifest fields present (pack id/name/version)
- No duplicate pack ids
- Definition assets are of the expected types
- Definition IDs are not duplicated inside the pack
- Asset paths are valid and install location is writable

See:

- [Content Pack Installer](content-pack-installer.md)