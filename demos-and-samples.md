# 🧪 Demos & Samples

ZOA ships demo scenes, demo content, and helper tooling as Unity **Samples**.

This keeps your core project clean: you import demos only when you want them.

## Importing the demo

1. Open **Window → Package Manager**
2. Select **ZOA Equipment**
3. In the **Samples** panel, import **Equipment Demo**

Unity will copy the sample files into:

- `Assets/Samples/ZOA Equipment/<version>/Equipment Demo/`

The demo includes:

- Demo definitions (weapons, attachments, inventory items)
- A demo scene generator / wizard
- Runtime UI for inventory + equipment
- Weapon modding inspector demo integration (if installed)

## Demo Wizard

Open:

- **Tools → ZOA → Equipment → Demos → Wizard**

Typical workflow:

1. **Build or update demo definitions** (Game Database)
2. **Generate/Open the demo scene**
3. Press Play and use the default hotkeys to open inventory UI

## Demo scene bootstrap

The demo generator can create or update:

- A Main Camera
- A Directional Light
- A simple ground plane
- An EventSystem configured for the Input System (when available)

> If your project already has a camera/lighting/player controller, use the [Project Configurator](project-configurator.md) instead of generating a full demo scene.

## Project Configurator vs Demo Generator

Use **Demo Generator** when:

- You want a clean, standalone demo scene to validate the package
- You want to see how the sample content is structured

Use **Project Configurator** when:

- You already have your own level and player controller
- You want to add ZOA inventories/loot containers to an existing project
- You want only the minimal runtime objects needed to test interaction

## Sample content packs

Some large content is distributed as optional packs:

- Genre weapon sets (Sci-Fi, WWII, Fantasy, etc.)
- Country/region subsets (US/EU modern, Russian modern, etc.)

Install them via the [Content Pack Installer](content-pack-installer.md).