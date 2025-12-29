# 🧯 Troubleshooting

This page collects the most common “gotchas” when integrating ZOA Equipment in Unity 6.

## Input System issues

### My `.asmdef` reference keeps disappearing

In C#, you `using UnityEngine.InputSystem;`.

But in an assembly definition (`.asmdef`) the correct assembly names are:

- `Unity.InputSystem`
- `Unity.InputSystem.UI`

If you try to add `UnityEngine.InputSystem` as an asmdef reference, Unity will remove it because there is **no assembly with that name**.

### I can’t drag an action into an InputActionProperty field

Make sure you drag an **InputActionReference** (or an action from the `.inputactions` asset that produces an `InputActionReference`) and not a single binding.

See: [Input System](input-system.md)

## IMGUI lifecycle errors (Unity 6)

### “You can only call GUI functions from inside OnGUI”

Unity 6 is stricter about IMGUI usage. If you access `GUI.skin` or create GUI styles in `Awake`/`Start`, you may see:

> You can only call GUI functions from inside OnGUI.

**Fix:** move GUI-style initialization into `OnGUI()` (or lazy-initialize on first `OnGUI`).

This commonly affects IMGUI-based runtime screens such as `ZOAEquipmentInventoryUIScreen`.

## Prefab generation errors

### “Can’t save part of a Prefab instance as a Prefab”

This happens when you attempt to save a child object (or a nested prefab instance) as if it were the root of a prefab asset.

If you encounter this while generating a weapon preset:

- Ensure you are saving a **new instantiated root** and not a transform under a prefab instance.
- When in doubt, `Instantiate` the source prefab, operate on the clone, and save the clone root.

The **Create Weapon Preset** wizard handles this for you when using current versions.

## UI Toolkit style errors

### `IStyle` does not contain a definition for `gap`

Unity UI Toolkit does not expose a CSS-style `gap` property on `IStyle` in all Unity versions.

Use:

- `rowGap`
- `columnGap`

(or provide spacing using margins/padding on child elements).

## Save / Load issues

### NullReferenceException in `ZOASaveSystem.ApplyInventory`

A common cause is that the save system is trying to apply inventory slot/item data to a runtime inventory that has not been fully constructed or mapped yet.

Checklist:

- Ensure the target `InventoryRuntime` exists and has been registered with the save system before load.
- Ensure item instances referenced by the save are present in the `loadedItems` map.
- Ensure the inventory has a slot backing store before applying items.

If you are loading at `Start()`, consider delaying load by one frame (or until your database/services are initialized).

## Redis backend compilation issues

### Missing `Microsoft.CSharp.RuntimeBinder...` (dynamic)

Unity builds (especially IL2CPP) do not always support C# `dynamic` usage the same way a desktop .NET build does.

If you see compiler errors referencing `Microsoft.CSharp.RuntimeBinder`:

- Remove `dynamic` usage from the backend implementation
- Use strongly-typed APIs or reflection instead
- Avoid depending on `Microsoft.CSharp` runtime binder in runtime assemblies

---

## Preventing contract drift (for maintainers)

If you are actively developing or extending ZOA packages, one of the easiest failure modes is **contract drift**:

- A type or method signature changes in a runtime package.
- Sample code (or editor tooling) still calls the old API.
- The project compiles in one configuration but breaks in another.

### Why this happens often in Unity packages

Unity makes this more likely because:

- Samples are copied into `Assets/Samples/...` and are then **decoupled** from the package source.
- Multiple asmdef boundaries can hide missing references until you change a define / platform / build target.
- Editor scripts and runtime scripts often compile in different passes (and different assemblies).

### Recommended permanent fixes

These steps dramatically reduce drift:

1. **Treat samples as build artifacts**
   - Do not hand-edit imported sample files.
   - If you need to change a sample, change it in the package, then re-import the sample.

2. **Add a compile gate for samples**
   - Include a small “samples validation” assembly (Editor-only is fine) that references every sample script.
   - Make CI fail if samples do not compile.

3. **Stabilize public contracts**
   - Keep a small set of public interfaces/classes stable (`Core` / `Contracts`).
   - Avoid having samples depend on internal implementation details.
   - Prefer wrapper services (e.g., an `IInventoryUiBindingService`) over direct access to deep types.

4. **Use API baselines for breaking changes**
   - When you intentionally change a public signature, update:
     - runtime package
     - editor tooling
     - samples
     - docs
   - In CI, build both “runtime only” and “runtime + samples” configurations.

5. **Automate sample re-export**
   - If you ship samples that mirror package code, generate them during release (or at least verify them).

If you follow the above, you’ll stop re-introducing old signature mismatches during fast iteration.
