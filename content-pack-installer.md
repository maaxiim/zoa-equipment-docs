# ⬇️ Content Pack Installer

ZOA ships with a **Content Pack Installer** so teams can add (and remove) large sets of definitions—weapon sets, manufacturers, weapons, attachments, presets, icons, prefabs—without bloating every project with content they will never use.

You can think of a content pack as an **optional feature pack**:

- Your core game database stays lean.
- Designers can install a genre pack (e.g., *WWII* or *Fantasy*) only when needed.
- Multiple packs can be installed side-by-side.
- Packs can be validated before import.

## Where to find it

Open the installer from:

- **Tools → ZOA → Equipment → Content Pack Installer**

Or open:

- **Tools → ZOA → Equipment → Control Center**
- Navigate to the **Content Packs** section and click **Open Content Pack Installer**.

## How packs are discovered

The installer searches for packs in two places:

1. **Samples / feature packs shipped with the package** (installed via Unity Package Manager “Import” into `Assets/Samples/...`).
2. **Project-local packs** under your project’s `Assets/` tree.

When a pack is discovered, it appears under **Available Packs**.

## Using the UI

### Available Packs (left panel)

- Lists every discovered pack.
- Click a pack to see its metadata and the itemized list of definitions contained in the pack.

Tip: if you have many packs, keep the left panel narrow and use the right panel as your “details + logs” area.

### Validation / Install Log (right panel)

This panel serves two purposes:

1. **Validation report** — what is missing, malformed, or unsafe to import.
2. **Install log** — what was copied/created/updated.

When you click a pack in the left panel, the log panel should also list **the definitions inside the pack** (by type and/or asset path). This makes it easy to verify what will be installed before you press the install button.

### Actions

Typical workflow:

1. Select a pack.
2. Click **Validate**.
3. If validation passes, click **Install**.
4. Optionally click **Rebuild Database** (if prompted) so the runtime database/index is updated.

Uninstall is supported for packs that were installed via this tool.

## Validation rules

The installer validates both the **pack manifest** and the **contents**.

Common validation checks include:

- A valid manifest (id/name/version).
- All referenced assets exist.
- All assets are of expected types (e.g., weapon set definitions, weapon model definitions, attachment definitions, etc.).
- No duplicate `DefinitionId`s inside the pack.
- Destination folders are valid and writable.

If a pack fails validation, the tool should show:

- **What failed** (missing fields, invalid IDs, missing assets, duplicates)
- **What you should do to fix it**

## Install location

By default, installed packs are copied into a project-local folder (commonly under `Assets/ZOA/ContentPacks/<PackId>/...`).

This is intentional:

- You can commit installed packs to source control.
- The project becomes reproducible across machines.

## Recommended pack structure

A practical structure that works well with Unity projects:

- `PackManifest.json` (or ScriptableObject-based manifest)
- `Definitions/` (weapon sets, manufacturers, models, attachments, presets)
- `Prefabs/` (weapon base prefabs, attachment prefabs, preset prefab variants)
- `Icons/` (optional; can be generated later via Icon Studio)
- `Materials/` / `VFX/` (optional)

## When to rebuild the database

After installing or uninstalling a pack, the runtime database/index needs to be up-to-date.

If your project uses a `GameDatabaseBuilder` or similar database registry:

- Run **Build/Update** after pack changes.
- The installer may provide a **Rebuild Database** button when applicable.

## Best practices

- Treat packs as **versioned assets**. Increment pack version whenever you change definitions.
- Keep pack IDs stable once published.
- Prefer “additive” updates: avoid breaking IDs in already-installed packs.
- If you need regional variants (e.g., “Modern Warfare – Russian”), ship them as separate packs, not as conditionals inside one giant pack.