# Demos and Samples

ZOA packages ship demo content using Unity’s **Samples** workflow.

This is intentional:

- The package cache stays clean and immutable
- Teams can import demo content into `Assets/` and freely modify/delete it
- Optional content (genre weapon packs) can be installed without bloating every project

---

## Equipment Demo sample

In Package Manager:

1. Select **ZOA Equipment**
2. Open **Samples**
3. Import **Equipment Demo**

The demo sample typically includes:

- A demo scene generator (environment, player, camera, light)
- Demo definitions (items, weapons, attachments, containers)
- Demo UI prefabs (inventory/equipment UI + debug HUD)
- Utility scripts used only by the sample

### Generation menu items

After importing, you will see menu items such as:

- **Tools → ZOA → Equipment → Demos → Create or Update Demo Definitions**
- **Tools → ZOA → Equipment → Demos → Create or Update Demo UI Prefabs**
- **Tools → ZOA → Equipment → Demos → Generate Demo Scene (Open)**

---

## Definition-first workflow

Even in the demo, the intended pipeline is:

1. Author definitions (manually or via Definition Studio)
2. Build/update your `GameDatabase`
3. Run/inspect in demo scene
4. Generate icons/silhouettes via Icon Studio as needed

---

## Optional content packs (genre weapon sets)

To avoid shipping every project with thousands of irrelevant definitions, ZOA supports optional **Content Packs**.

A content pack is typically distributed as one of:

- A Sample (recommended for early iterations)
- A separate UPM package (recommended for large-scale content libraries)
- A “definition generator” editor script that installs content into your project (useful when schema evolves frequently)

See **Content Packs** for recommended structure and a proposed pack catalog.
