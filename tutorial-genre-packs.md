# 🗺️ Genre Packs

This tutorial shows how to install (and validate) weapon packs for a specific genre, e.g. **WWII**, **Science Fiction**, or **Cosmic Horror**.

The workflow is the same for all packs.

## 1) Open the installer

Menu: **Tools → ZOA → Equipment → Content Pack Installer**

The window has two main panels:

- **Available Packs** (left)
- **Validation / Install Log** (right)

When you click a pack on the left, the right panel will show the pack details and the definitions it contains.

## 2) Validate a pack

Select a pack and click **Validate**.

Validation checks for:

- Missing or malformed manifests
- Duplicate IDs
- Missing definition assets
- Broken references

If validation fails, fix the issue in the pack folder and validate again.

## 3) Install a pack

Select the pack and click **Install**.

By default, packs are installed into:

- `Assets/ZOA/ContentPacks/<PackId>/`

After install, you typically want to rebuild your game database so the new definitions become available:

- Click **Rebuild Database** (inside the installer), or
- Use the database tools in the Control Center

## 4) Uninstall a pack

Select an installed pack and click **Uninstall**.

The installer removes the installed copy of the pack from your project, returning you to a “clean” state.

## Example setup patterns

### Pattern A: A WWII-only project

Install:

- `WWI` (optional)
- `WWII`

Skip:

- `ScienceFiction`, `CosmicHorror`, `Western`, ...

### Pattern B: A modern shooter

Install:

- `ModernWarfare_US_EU` or `ModernWarfare_Russian`
- (Optional) `ModernWarfare` for shared baselines

### Pattern C: An ancient setting

Install:

- `AncientWorld`
- One or more culture packs (`AncientRoman`, `AncientJapanese`, `AncientChinese`, `AncientMesopotamian`)

## Next steps

- Use the [Weapon Definition](tutorial-weapon-definitions.md) tooling to create your own manufacturers and weapon families.
- Use the [Create Weapon Presets](weapon-preset-wizard.md) wizard to generate spawn-ready presets and icon prefab variants.