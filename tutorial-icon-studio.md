# Generate Icons with Icon Studio

Icon Studio is the editor pipeline used to generate high-quality icons and silhouettes for inventory items, weapons, and attachments.

It is designed to support:

- Consistent “inventory card” iconography
- Grid placement silhouettes
- Batch processing for large libraries
- HDRP-friendly rendering by default (without hard-locking you to a render pipeline)

---

## Prerequisites

- You can open **Tools → ZOA → Equipment → Control Center (UITK)**
- You have definitions that reference 3D prefabs (recommended) via an “icon prefab” field
  - e.g., `ItemDefinition.iconPrefab`

---

## Step 1: Prepare icon prefabs

For best results, create dedicated **icon prefabs** rather than reusing gameplay prefabs.

Recommended properties:

- Clean pivot and scale
- No gameplay scripts (or scripts disabled)
- Simple colliders removed (optional)
- A stable orientation so all icons are framed consistently

Folder suggestion:

- `Assets/Art/IconPrefabs/Weapons/`
- `Assets/Art/IconPrefabs/Attachments/`

Assign these prefabs on your definitions.

---

## Step 2: Open Icon Studio

1. Open **Tools → ZOA → Equipment → Control Center (UITK)**
2. Navigate to the **Icons** section/tab (Icon Studio)

---

## Step 3: Select targets

Icon Studio typically supports:

- Selecting one or more definitions
- Filtering by type (items, weapons, attachments)
- Optionally selecting “only missing icons/silhouettes”

---

## Step 4: Configure output

Choose:

- Output folder (example: `Assets/Art/Icons/ZOA/Generated/`)
- Icon size (e.g., 256×256, 512×512)
- Padding / crop settings
- Background style (transparent vs solid)

---

## Step 5: Render icons

Run the render:

- The renderer instantiates the icon prefab in a temporary render scene
- It frames the object, renders to a texture, and writes a PNG into your project
- It applies the generated texture back to the definition (icon field)

### Fallback: block model rendering

If a definition has no icon prefab assigned, Icon Studio can render a **block model** based on the item’s inventory footprint. This is intended for early prototyping and ensures your library still has usable icons.

---

## Step 6: Render silhouettes

Silhouettes are useful for:

- Placement previews
- “Ghost” overlays on occupied cells
- Stack overlays and mod-state overlays (weapons)

Render silhouettes similarly and assign them back to the definition.

---

## Step 7: Validate in UI

Open the demo inventory UI and confirm:

- Icons display correctly for all items
- Silhouettes match footprints in the grid
- Attachment icons render clearly at small sizes

---

## Best practices

### Consistency beats realism

A consistent icon set is more usable than ultra-realistic icons with inconsistent camera framing.

- Standardize camera angle across the library
- Standardize lighting
- Standardize padding

### Make “weapon class” readable

For weapons, ensure the silhouette communicates:

- pistol vs long gun
- shotgun vs rifle
- heavy support vs precision rifle

Class readability matters more than fine detail at small icon sizes.

### Store generated assets in predictable folders

This makes it easy to:

- regenerate icons without clutter
- exclude generated icons from certain branches (if desired)
- migrate pipelines later

---

## Next step

Continue with:

- **Tutorials → Install Genre Weapon Packs**
