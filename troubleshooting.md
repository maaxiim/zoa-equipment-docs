# Troubleshooting

This page captures common issues encountered when integrating ZOA packages into real Unity projects.

---

## UI doesn’t respond to clicks / input

Checklist:

- Ensure there is an **EventSystem** in the scene.
- Ensure the EventSystem uses **InputSystemUIInputModule** (not StandaloneInputModule).
- Ensure your player controller is not permanently locking the cursor while UI is visible.
- Ensure your UI Canvas has a GraphicRaycaster and is not set to an ignored layer.

In the demo:
- Inventory UI unlocks cursor while visible.
- Player look input is ignored while cursor is unlocked.

---

## Can’t assign InputActionProperty from my actions asset

Ensure:
- Your `.inputactions` asset exists and is imported
- You are dragging the **action**, not an individual binding
- You are using `InputActionReference` for action assets

If needed:
- Create a dedicated “ZOA” action map and assign references explicitly.

---

## Redis backend fails to compile (Microsoft.CSharp.RuntimeBinder errors)

If you see errors similar to:
- `Missing compiler required member 'Microsoft.CSharp.RuntimeBinder...'`

It usually means a `dynamic` call is present in code but the runtime binder is missing for your Unity compilation pipeline.

Fix options:
- Remove `dynamic` usage and use typed APIs or reflection.
- Avoid `dynamic` in packages intended for IL2CPP builds.

---

## Burst errors referencing Editor assemblies

If Burst fails with messages about missing `Assembly-CSharp-Editor` or similar:
- Ensure Editor-only code is inside an Editor assembly / Editor folder
- Ensure asmdef references do not leak Editor assemblies into Runtime assemblies

---

## Package assembly definition references revert

If asmdef references appear to “revert” after saving:
- Verify the asmdef is not in a package cache folder
- Prefer editing asmdefs in your local package source (not under Library/PackageCache)
- If using Git-based UPM, ensure you are editing the repo, not the cache

---

## Demo scene is missing camera/lights/terrain

Use the demo generator menu items:

- **Tools → ZOA → Equipment → Demos → Generate Demo Scene (Open)**

This will recreate missing environment objects.
