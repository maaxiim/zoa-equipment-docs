# 🔍 Runtime Weapon Modding Inspector

ZOA includes a runtime **Weapon Modding Inspector** UI inspired by systems like *Escape from Tarkov*: you can inspect a weapon, see its mount points, and install or detach compatible attachments.

This UI is intended to be opened from your inventory UI, e.g. by **right-clicking** a weapon item.

## What it does

- Renders a 3D preview of the weapon (rotatable camera rig)
- Lists weapon mount points
- Shows which attachment is installed in a mount point (if any)
- Lets you install a compatible attachment from an inventory
- Lets you detach an installed attachment back into an inventory

> The default implementation focuses on correctness and integration. You can customize the look-and-feel (drag/drop, slot overlays, animations) for your project.

## Prefab / component

The runtime inspector is driven by:

- `WeaponModdingInspectorUI` (uGUI)

It can be placed into your scene as a prefab or created at runtime.

### Creating the default hierarchy (optional)

If you do not want to build the hierarchy by hand, you can call:

```csharp
// Creates a Canvas + background + preview texture + mount list.
var inspector = WeaponModdingInspectorUI.BuildDefaultHierarchy(parentTransform);
```

## Opening the inspector

At runtime, open the inspector with a weapon item instance:

```csharp
// weaponItem is a ZOA.Inventory.Core.Items.ItemInstance that represents the weapon.
inspector.Open(weaponItem, sourceInventory);
```

- `weaponItem` is required.
- `sourceInventory` is optional but recommended. If provided, the inspector uses it as the default inventory to install/detach attachments.

### Typical inventory integration

A common pattern is:

1. Your inventory UI detects a right-click (or context menu) on a weapon item.
2. It calls `WeaponModdingInspectorUI.Open(itemInstance, inventoryComponent)`.
3. When the user closes the inspector, your UI refreshes.

## Compatibility and mount points

The inspector relies on the weapon modding system’s compatibility rules:

- Weapon model/family defines mount point types and constraints
- Attachments define which mount point types they can attach to

When you select a mount point, the inspector builds a list of **compatible attachments** available in the source inventory.

## Installing and detaching

From the inspector:

- **Install**: select a mount point → select an attachment from the available list → install
- **Detach**: select a mount point with an installed attachment → detach

Under the hood, this calls into the weapon instance service, which performs validation and inventory moves.

## Multiplayer considerations

If you are running in multiplayer:

- Treat attachment install/detach as **authoritative game state**.
- Perform the mutation on the server/host (depending on your networking backend).
- Replicate the updated weapon state to clients.

ZOA’s networking layer is designed to be **pluggable** (e.g., Netick or Netcode for GameObjects). Your networking adapter should be responsible for broadcasting weapon state changes.

## Customizing the UX

The default inspector uses a straightforward UI approach:

- A 3D preview render texture
- A mount point list
- Buttons for install/detach

Projects often extend this into a Tarkov-like experience:

- Visible slot overlays anchored to mount point transforms
- Drag-and-drop of attachments from inventory slots onto mount points
- Compatibility highlighting (green/red)
- Sound and animation hooks for open/close and install/detach

The recommended approach is to keep gameplay rules in services/definitions and keep the inspector as a view/controller.

## Next steps

- [Inventory UI](inventory-ui.md)
- [Weapon Modding package overview](weapon-modding.md)
- [Create Weapon Presets](weapon-preset-wizard.md)