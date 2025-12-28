# 🚀 Getting Started

This guide gets you from a fresh Unity project to a working ZOA Equipment demo, and shows how to integrate the runtime components into an existing scene.

## Requirements

- Unity **6000.3.x** (Unity 6) or newer (the demo and tools are tested on Unity 6000.3.2f1)
- Unity packages (recommended):
  - **Input System** (`com.unity.inputsystem`)
  - **TextMeshPro** (for runtime UI)

> If you do not install the Input System, most runtime systems still function, but you will lose default hotkeys and some UI conveniences.

## Install the packages

You can install ZOA packages the same way you install any UPM package:

- Add them via a scoped registry, Git URL, or local package path
- Ensure the packages appear in **Window → Package Manager**

At minimum, most projects will use:

- `com.zoa.foundation`
- `com.zoa.inventory`
- `com.zoa.equipment`

Add as needed:

- `com.zoa.weaponmodding`
- `com.zoa.persistence`
- `com.zoa.networking`

## Import samples (recommended)

ZOA ships demo assets via Unity’s **Samples** workflow.

1. Open **Window → Package Manager**
2. Select **ZOA Equipment**
3. In the **Samples** panel, import **Equipment Demo**

This will copy demo assets into:

- `Assets/Samples/ZOA Equipment/<version>/Equipment Demo/…`

## Create demo definitions + demo scene

Use the demo wizard:

- **Tools → ZOA → Equipment → Demos → Wizard**

From the wizard you can:

- Generate/update a demo Game Database
- Generate a demo scene
- Install optional content packs (depending on your setup)

If you want to start from a clean scene, the demo wizard can generate a complete demo environment.

## Add ZOA Equipment to an existing scene

If you already have your own level, player controller, cameras, etc, you should *not* generate the full demo scene.

Instead, use:

- **Tools → ZOA → Equipment → Project Configurator**

The Project Configurator can add:

- A minimal **player inventory + equipment** setup
- A **loot container** interactable
- The demo **inventory UI manager** (so you can test quickly)

You can then replace the demo player capsule and demo UI with your own systems.

## Next steps

- Learn the runtime state model: [Core Concepts](core-concepts.md)
- Learn the inventory + equipment definitions: [Inventory](inventory.md) and [Equipment](equipment.md)
- Create weapons and attachments: [Weapon Modding](weapon-modding.md)
- Install curated packs: [Content Packs](content-packs.md)