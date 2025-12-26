# Getting Started

This section takes you from an empty Unity project to a working demo that exercises the primary flows:

- Inventory (grid + bag)
- Equipment slots
- Container items (e.g., backpack with internal inventory)
- Weapon modding (mount points + attachments)
- Optional persistence + networking configuration
- Editor tooling (Control Center + Definition Studio + Icon Studio)

---

## Requirements

### Unity version

The packages are developed against Unity 6 / **6000.3.x**. The demo workflow has been validated on **Unity 6000.3.2f1**.

### Required Unity packages

- **Input System**: `com.unity.inputsystem`

ZOA demo components and the UI Toolkit debug tooling assume the Input System is installed and enabled.

### Project settings

1. Open **Edit → Project Settings → Player**
2. Set **Active Input Handling** to **Input System Package (New)** (or “Both” if you still have legacy input)
3. Unity will prompt for a restart

If your scene includes UI, ensure you have an **EventSystem** with **InputSystemUIInputModule**.

---

## Install the ZOA packages

If you are developing locally:

1. Copy package folders into your project under `Packages/`:
   - `com.zoa.foundation`
   - `com.zoa.inventory`
   - `com.zoa.weaponmodding`
   - `com.zoa.equipment`
   - `com.zoa.persistence` (optional but recommended if you want save/load)
2. Open **Window → Package Manager** and verify packages import successfully.

If you are distributing via Git/UPM, prefer “Add package from git URL” and keep your docs in GitBook (Git Sync).

---

## Import the demo sample

The reference demo content is shipped as a UPM Sample so it is optional and removable:

1. Open **Window → Package Manager**
2. Select **ZOA Equipment**
3. In the right panel, open **Samples**
4. Click **Import** on **Equipment Demo**

This creates demo/editor scripts and runtime prefabs under your project (outside the Package Cache), so teams can delete or modify them without touching the packages.

---

## Generate demo definitions, UI, and scene

Once the sample is imported, open the **ZOA Equipment Control Center**:

- **Tools → ZOA → Equipment → Control Center (UITK)**

From the Control Center (or directly via menu items):

- **Tools → ZOA → Equipment → Demos → Create or Update Demo Definitions**
- **Tools → ZOA → Equipment → Demos → Create or Update Demo UI Prefabs**
- **Tools → ZOA → Equipment → Demos → Generate Demo Scene (Open)**

This produces:

- Demo definitions under `Assets/ZOAEquipmentDemo/Definitions`
- Demo prefabs under `Assets/ZOAEquipmentDemo/Prefabs`
- A demo scene under `Assets/ZOAEquipmentDemo/Scenes`

---

## Default controls

The demo ships with sensible default actions/bindings. If you wire your own InputActions, you can override these by assigning InputActionReferences/InputActionProperties on the demo components.

Common defaults:

- Toggle Inventory UI: `I` / `Tab` / Gamepad `Y`
- Toggle Debug HUD: `` ` `` / `F1` / Gamepad `Start`
- Move: `WASD` / Arrow keys / Gamepad left stick
- Look: Mouse delta / Gamepad right stick
- Fire: Mouse left button / Gamepad right trigger
- Sprint: Left Shift / Gamepad left stick press
- Jump: Space / Gamepad south button

If an action reference is not assigned, ZOA demo components fall back to `ZOA.Foundation.Unity.Input.ZOAInputDefaults`.

---

## Verify it works

In the demo scene, verify:

- You can open/close the inventory UI (toggle keybind)
- You can drag items between inventories (player ↔ loot)
- You can equip an item into an equipment slot (e.g., chest armor into Chest)
- You can open a container item’s internal inventory (e.g., backpack contents)
- You can install/detach weapon attachments (weapon modding flow)
- (Optional) You can save/load via `ZOASaveSystem` when configured

---

## Where to go next

- Architecture and data model: **Core Concepts**
- Inventory rules and shapes: **ZOA Inventory**
- Weapon taxonomy + authoring: **ZOA Weapon Modding**
- Save backends: **ZOA Persistence**
- Multiplayer integration: **Networking**
- End-to-end tutorial: **Tutorials**
