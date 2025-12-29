# ✨ UI & Visuals

ZOA focuses on gameplay systems (inventory, equipment, modding) but ships enough UI to let you:

- Validate the systems in a demo scene
- Bootstrap your own UI quickly
- Use the provided UI as reference implementations

ZOA UI currently mixes a few Unity technologies depending on context:

- **Editor UI**: Unity UI Toolkit (Control Center, installer tools)
- **Runtime inventory UI**: IMGUI (fast iteration, zero prefab dependencies)
- **Runtime weapon inspector**: uGUI (Canvas + RenderTexture preview)

## Inventory UI

Inventory UI is covered in detail here:

- [Inventory UI](inventory-ui.md)

Highlights:

- Every runtime inventory is represented by an `InventoryComponent`
- UI screens can bind/unbind to different inventories (useful for loot containers)
- Equipment slots use a slot panel; bags/pouches use a grid panel

## Weapon Modding Inspector UI

The runtime inspector UI renders a 3D preview and presents mount points.

- [Runtime Weapon Modding Inspector](weapon-modding-inspector.md)

## Icon generation and beautification

ZOA includes tooling to generate icons so inventory UI can look presentable quickly.

Typical outputs:

- Item icons (PNG)
- Silhouettes / backgrounds
- Stacking indicators (count overlays)
- Weapon icons that reflect installed attachments (via preset prefabs)

See:

- [Icon Studio](tutorial-icon-studio.md)

> The icon workflow is render-pipeline dependent. If your project uses HDRP, you can target higher fidelity out of the box. URP/Built-in can still generate icons, but you may need to adjust lighting and post-processing.

## Theming

ZOA Equipment includes a **UI Theme Manager** that can apply a consistent look & feel to the Inventory UI and Debug HUD. Themes are provided as assets (and optional Theme Packs) so teams can quickly match their project genre without rewriting UI code.

See: [UI Theme Manager](ui-theme-manager.md).

## Best practices

### Keep UI as a view
Treat inventory/equipment as authoritative state and UI as a view:

- Inventory UI should **read** from runtime components
- Interactions (move, split, attach, detach) should go through runtime services
- The same inventory can have multiple UIs (spectator / admin tools)

### Prefer services for gameplay operations
UI should not directly mutate backing stores. Instead, use:

- Inventory operations (`TryMoveTo`, `TryRemove`, etc.)
- Weapon modding operations (`TryInstallFromInventory`, `TryDetachToInventory`)

This keeps persistence and networking predictable.
