# 🧙 Project Configurator

The **Project Configurator** is an editor utility that helps you add ZOA Equipment to *any* scene—whether you are starting from an empty scene or integrating into an existing project.

It is intentionally split from the demo generator:

- The **Demo generator** creates a fully self-contained demo scene with sample content.
- The **Project Configurator** adds only what is required to make inventories, equipment, loot containers, and interaction work in your current scene.

## Where to find it

Open from:

- **Tools → ZOA → Equipment → Project Configurator**

## What it can add

### Scene bootstrap

Adds (or updates) standard Unity scene primitives that many projects need to test quickly:

- **Main Camera** (tagged `MainCamera`)
- **Directional Light**
- A simple **ground plane**
- An **EventSystem** (and, if available, an `InputSystemUIInputModule`)

This is designed for “blank scene” workflows.

### Player + interaction

Creates a minimal player stand-in (typically a Capsule) and can add:

- A ZOA **player interactor** component (raycasts forward and triggers interactions)
- A **player inventory** (`InventoryComponent`)
- A **player equipment** component (`EquipmentComponent`)

> The generated player is intentionally minimal. Replace it with your own character controller at any time.

### Loot containers

Creates a loot container (crate/chest stand-in) with:

- A dedicated `InventoryComponent` (the container’s storage)
- A loot container interactable that can be opened/closed

When opened, the loot container inventory can be routed into a UI panel.

### Runtime UI (OnGUI)

Adds a simple runtime UI manager (IMGUI-based) intended for:

- Debugging
- Rapid prototyping
- Demo scenes

It creates a `ZOAInventoryUIScreenManager`, which can manage:

- A **player inventory UI**
- A **player equipment UI**
- A **loot container UI** (bound dynamically to whatever loot container is currently opened)

## How interaction works

The default scene tools provide a simple interaction loop:

1. Player points at an interactable (loot crate, etc.).
2. Player presses an **Interact** action.
3. The interactable opens and binds its inventory to the loot UI.
4. Pressing **Cancel/Close** hides the loot UI and closes the container.

## Input System notes

ZOA targets the **Unity Input System** for input.

The Project Configurator scene tools are designed to be resilient:

- If the Input System package is installed, the EventSystem uses `InputSystemUIInputModule`.
- The interactor can use a lightweight polling strategy that works even if your own input stack is more complex.

In a production game, you will typically:

- Bind Interact/Open/Close actions to your project’s input actions.
- Route those actions into your interaction layer.

## Recommended workflow

### Starting from a blank scene

1. Open the Project Configurator.
2. Click **Create/Update Scene Bootstrap**.
3. Click **Create/Update Player + Inventory**.
4. Click **Create Loot Container**.
5. Click **Create/Update UI Manager**.
6. Press Play.

### Integrating into an existing game scene

1. Open the Project Configurator.
2. Skip the bootstrap steps if you already have camera/light/EventSystem.
3. Add only what you need (inventories, loot containers, UI manager).

## Scaling patterns

### Many loot containers

It is common to have 100+ loot containers in a scene.

Recommended pattern:

- Each loot container has its own `InventoryComponent` with a unique persistent identity.
- You keep **one** loot UI panel.
- When the player opens a container, you **bind** the loot UI to that container’s inventory.

### Multiple players

In multiplayer, each local client typically has:

- Their own player inventory and equipment components.
- Their own local UI instance.

Server-authoritative inventory state is synced via the networking adapter.

## Extending the tool

The Project Configurator exists to remove friction, but it is not intended to be a hard dependency.

If your project needs custom behavior (animations, sounds, UI transitions), you can:

- Replace the provided interactables with your own implementations.
- Use the same underlying `InventoryComponent` / `EquipmentComponent` contracts.
- Keep the installer + wizards for definitions and content.