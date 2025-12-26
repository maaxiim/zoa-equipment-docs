# UI and Visuals

ZOA provides two layers of UI/visual support:

1. **Editor tooling** (Control Center, Definition Studio, Icon Studio)
2. **Runtime UI patterns** (inventory grids, equipment panels, debug HUD)

The packages intentionally avoid forcing a single UI architecture; the demo is meant to be a reference implementation that teams can replace.

---

## Inventory UI concepts

### Icons and silhouettes

Definitions support:

- **Icon texture**: what you show in the UI
- **Silhouette texture**: a simplified shape used for:
  - placement previews
  - blocked/overlap indicators
  - attachment-aware overlays

### Stack indicators

Stacks are represented as runtime state; UI typically shows:

- quantity / count
- max stack size (optional)
- weight (optional)
- warning state when constraints are violated

### Attachment-aware visuals

Weapon modding introduces an important UX requirement:

- A weapon’s icon may need to change based on installed attachments

ZOA supports two primary strategies:

1. **Static icon sets** (hand-authored variants, selected by installed attachment tags)
2. **Dynamic icon rendering** (Icon Studio pipeline renders a new icon)

---

## Icon Studio

Icon Studio is an editor workflow for producing consistent, high-quality icons and silhouettes.

### Inputs

- A **3D prefab** assigned to the definition (e.g., `ItemDefinition.iconPrefab`)
- Render settings (camera framing, background, padding)

### Outputs

- **Icon texture** (UI-ready)
- **Silhouette texture** (UI overlay/preview-ready)

### Pipeline notes

- The renderer targets high-quality results and is HDRP-friendly by default.
- The workflow is not pipeline-locked; it can render basic output even outside HDRP.
- Post-processing is handled in editor utilities (crop/pad/composite).

---

## Demo UI prefabs

The demo sample includes prefabs that demonstrate:

- inventory panel with grid slots
- equipment panel with slot widgets
- a debug HUD for spawning items and inspecting runtime state

These are generated/installed via:

- **Tools → ZOA → Equipment → Demos → Create or Update Demo UI Prefabs**

Teams can treat these as:

- A starting point for production UI, or
- A reference implementation to rewrite in their own UI framework

---

## Input routing and UI interaction

A common failure mode is:

- Player controller locks cursor and eats pointer input
- UI becomes non-interactive

The demo addresses this by:

- Separating **gameplay** vs **UI** action maps
- Unlocking cursor when UI is visible
- Using the `InputSystemUIInputModule`

See **Input System** for practical setup guidance.

---

## Recommended production patterns

- Keep definition icons and silhouettes in a dedicated folder (e.g., `Assets/Art/Icons/ZOA/`).
- Keep prefabs used for icon rendering in a separate folder (e.g., `Assets/Art/IconPrefabs/`).
- Automate icon generation as part of your authoring workflow (Icon Studio batch mode).
- For weapons, standardize mount point naming and use consistent camera framing to keep icons comparable.
