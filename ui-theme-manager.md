# UI Theme Manager

ZOA Equipment includes a **runtime UI Theme Manager** that lets you skin ZOA’s runtime UI (Inventory UI, Debug HUD, and other IMGUI screens) with consistent:

- Color palettes (window/panel/cell, borders, text, accents)
- Texture overlays (window/panel/cell/button)
- Typography (font selection + sizing)
- Genre-flavoured UI decoration via **Theme Packs**

The design goal is:

- **Looks good out of the box** (dark, clean, high-contrast)
- **Stays readable** at multiple resolutions
- **Is modular** so projects only install the UI styles they want

---

## What the Theme Manager affects

The Theme Manager is intended to style ZOA’s runtime UI surfaces, including:

- **Inventory UI** (grid inventories, equipment slot panels, loot container panels)
- **Debug HUD**
- **Weapon Modding Inspector UI** (where applicable)

> If a screen hasn’t been updated to consume theme settings yet, it will fall back to default styling.

---

## Key assets

### ZOAEquipmentUiThemeAsset
A theme asset is a ScriptableObject that stores all visual values the runtime UI needs.

Typical fields include:

- **Colors**: window, panel, cell/slot, border, text, muted text, accent, success, danger
- **Textures**: window background, panel background, cell/slot background, button, button-hover
- **Typography**: font, title size, body size

### Theme Settings
Theme selection is stored in a small settings object so you can:

- Choose an **Active Theme**
- Swap themes at runtime (for testing and previews)

---

## Default Theme Packs

ZOA Equipment ships with several **genre packs** as installable theme packs. These are meant as:

- Good-looking defaults for common genres
- Reference implementations for your own studio themes

Included packs:

- **Survival**: rugged, worn panels, amber highlights
- **Fantasy**: warmer tones, subtle ornament, parchment-like accents
- **Sci‑Fi**: crisp panels, neon accent lines, high-contrast text
- **Horror**: darker backgrounds, desaturated base palette, “danger” accent emphasis

> You can install theme packs without installing weapon content packs (and vice versa).

---

## Using the Theme Manager in a scene

### 1) Add the manager
Add the **ZOA Equipment UI Theme Manager** component to a scene (or let the Demo/Scene wizards add it for you).

### 2) Select a theme
Assign an active theme (or select one via the Theme Manager editor window).

### 3) Open runtime UI
Open Inventory UI / Debug HUD and confirm the theme applies.

If a theme is not set or cannot be loaded, ZOA UI falls back to the default theme.

---

## Editor workflow

### Theme Manager Window
The Theme Manager UI lives under the ZOA editor tooling (Control Center / Tools menu, depending on your install).

Capabilities include:

- Browse installed themes
- Set Active Theme
- Create a new theme asset
- Preview changes quickly against runtime UI
- Export/share themes as theme packs

### Preview tips
- Test both **dark** and **bright** environments.
- Verify text contrast on all panels.
- Check slot readability when icons contain a lot of detail.

---

## Creating and distributing Theme Packs

A Theme Pack is a small, installable unit that contains:

- One or more **ZOAEquipmentUiThemeAsset** assets
- Optional textures/fonts used by the themes
- Metadata (name, version, description)

Theme packs are installed through the same “content pack” installer pipeline used elsewhere in ZOA.

Recommended workflow:

1. Create a theme (or duplicate an existing one).
2. Add/author textures and fonts.
3. Test in a demo scene.
4. Export as a pack.
5. Install the pack in a clean project and validate dependencies.

---

## Best practices

- Treat themes like **content**: version them, review them, and validate them.
- Prefer **fonts with clear numerals** (stack counts, grid coordinates, etc.).
- Keep accent color usage consistent:
  - Accent: selection / active panel
  - Success: valid drop / compatible slot highlight
  - Danger: invalid drop / error states

---

## Next steps

- [Inventory UI](inventory-ui.md)
- [UI & Visuals](ui-and-visuals.md)
- [Weapon Modding Inspector](weapon-modding-inspector.md)

## Editing themes in the Editor

Open the Theme Manager from the ZOA menu:

- **Tools ▸ ZOA ▸ UI ▸ Theme Manager** (or from the Control Center if you prefer a single hub)

From the Theme Manager you can typically:

- Create a new theme asset
- Duplicate an existing theme
- Modify colors/textures/fonts
- Preview changes live in a running scene
- Export a theme as a reusable Theme Pack

### Live preview
For best results:

1. Open a demo scene (or your own gameplay scene).
2. Open the Inventory UI and Debug HUD.
3. Adjust a theme and watch it update in real time.

> IMGUI-style UIs are generally rendered each frame; when the theme changes, the new values apply the next time UI draws.

---

## Theme Packs

Theme Packs are how you distribute UI look & feel as optional, installable content.

A Theme Pack usually contains:

- One or more **ZOAEquipmentUiThemeAsset** assets
- Optional supporting assets (textures, fonts)
- Metadata (pack name, version, description)

### Installing Theme Packs
Theme Packs are installed via the **Content Pack Installer** (Control Center) similarly to weapon packs.

Once installed:

- The themes become available in the Theme Manager.
- You can set any installed theme as the active theme.

---

## Runtime best practices

- **Keep contrast high**. Inventory UIs contain lots of small text and icons; low contrast themes feel stylish but become unusable fast.
- **Pick one accent color** and use it consistently (selection, highlights, hover states).
- **Use muted text** for “metadata” (IDs, debug labels) so primary UI remains readable.
- **Avoid heavy textures** for cells/slots unless you can still see silhouettes and rarity outlines.

---

## Troubleshooting

### Theme does not apply
Check:

- The scene contains a Theme Manager instance.
- The Active Theme is set.
- Your Inventory UI/Debug HUD is the latest version that consumes the theme values.

### Fonts look unchanged
Fonts only apply if the themed UI surface uses the Theme Manager font settings. If you are using custom UI prefabs, ensure they read from the theme settings.
