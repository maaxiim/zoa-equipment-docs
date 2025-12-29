# 🛠️ Editor Tools

ZOA provides editor tools under the **Tools → ZOA** menu.

> If you see menu items in multiple places, make sure you are on a recent build: ZOA tooling is standardized under **Tools/ZOA/...**.

## ZOA Equipment Control Center

Menu: **Tools → ZOA → Equipment → Control Center**

The Control Center is the “home base” for working with ZOA Equipment. It focuses on **project-wide** tasks:

- Installing and validating content packs
- Building or updating the game database
- Creating demo definitions and scenes
- Debug and diagnostics UI

### Common workflows

- **Rebuild Game Database** after installing/removing packs or changing definitions
- Use **Debug HUD** and inventory inspector pages to validate runtime state

## Definition Studio

Menu: **Tools → ZOA → Equipment → Authoring → Definition Studio**

Definition Studio is a unified editor for creating and browsing `DefinitionBase` assets.

It includes:

- A **Definitions** tab: browse all ZOA definition types, create new definition assets, and edit them using Unity’s standard inspector.
- A **Weapon Taxonomy** tab: a guided workflow for authoring weapon sets, families, classes, models, manufacturers, calibers, etc.

Typical workflow:

1. Create (or select) a **Weapon Set**
2. Create manufacturers / families / classes for that set
3. Create weapon models and fill in their prefabs and metadata
4. Optionally use the preset wizard (below) to generate spawnable presets

## Content Pack Installer

Menu: **Tools → ZOA → Equipment → Content Pack Installer**

The Content Pack Installer installs optional definition packs into your project and performs validation.

See: [Content Pack Installer](content-pack-installer.md)

## Project Configurator

Menu: **Tools → ZOA → Equipment → Project Configurator**

Use this when you want to add ZOA Equipment to an *existing* scene (or bootstrap an empty scene) without generating demo content.

See: [Project Configurator](project-configurator.md)

## UI Theme Manager

The **UI Theme Manager** lets you create, edit, preview, and install UI themes for ZOA’s runtime UI.

You can use it to:

- Build a clean, readable dark UI (default)
- Install genre-flavoured Theme Packs (Survival, Fantasy, Sci-Fi, Horror)
- Export your own themes as Theme Packs for distribution

Menu:

- Tools ▸ ZOA ▸ UI ▸ Theme Manager

See: [UI Theme Manager](ui-theme-manager.md)

## Debug HUD Item Spawner

The runtime **ZOA Equipment Debug HUD** includes an Item Spawner panel that can create items and place them into inventories for fast iteration:

- Spawn a single item and **drag it** into a target inventory panel
- Spawn item **groups** (packs/kits)
- Choose a destination inventory explicitly (e.g., Player Backpack, Loot Container)

If drag-and-drop is not working, verify your scene has an **EventSystem** and the correct input module (Input System).


## Demo Wizard

Menu: **Tools → ZOA → Equipment → Demos → Wizard**

The demo wizard is a convenience flow that:

- Creates demo definitions (if missing)
- Creates/updates a demo scene
- Installs the necessary runtime components to make the demo playable

See: [Demos & Samples](demos-and-samples.md)

## Weapon Modding wizards

Weapon modding includes dedicated editor tooling under **Tools → ZOA → Weapon Modding**.

### Create Weapon Preset

Menu: **Tools → ZOA → Weapon Modding → Create Weapon Preset…**

Generates a preset (definitions + prefab) from a model, optionally installing attachments and auto-detecting mount points.

See: [Create Weapon Presets](weapon-preset-wizard.md)

## Notes on UI technologies

ZOA uses multiple Unity UI technologies depending on context:

- **UI Toolkit** for modern editor windows (Control Center, Definition Studio)
- **IMGUI** for some legacy/editor workflows and some lightweight runtime UI
- **uGUI** (Canvas-based) for runtime components that benefit from standard Unity UI (e.g., the Weapon Modding Inspector)
