# 🎮 Input System

ZOA uses Unity’s **Input System** package (`com.unity.inputsystem`) for all input.

Design goals:

- Demo scenes work out-of-the-box with sensible defaults
- Projects can override bindings by supplying action references
- UI and gameplay input can coexist without “cursor lock kills UI” issues

---

## The pattern: explicit reference + fallback

Many ZOA components expose `InputActionProperty` fields.

Intended behaviour:

1. If the user assigns an action reference in the Inspector → use it
2. Else → create/use a default action with common bindings

This is implemented via:

- `ZOA.Foundation.Unity.Input.ZOAInputDefaults`
- `ZOA.Foundation.Unity.Input.ZOAInputHelper.ResolveAction(...)`

This pattern is especially important for prefabs shipped in Samples: they must remain functional even if the host project has not yet created a full input setup.

---

## Default bindings

`ZOAInputDefaults` defines helper methods such as:

- Toggle inventory UI (Keyboard: `I` and `Tab`, Gamepad: `Y`)
- Toggle debug HUD (Keyboard: `` ` `` / `F1`, Gamepad: `Start`)
- Interact / open container (commonly `E`, Gamepad `X`)
- Optional “cursor lock toggle” / “UI mode” actions (project-dependent)

Projects should treat these as **convenience defaults**, not as a final control scheme.

---

## UI input vs player input

A common issue in first-person demos is:

- Player controller locks the cursor and captures mouse delta
- UI can no longer be interacted with

The reference demo addresses this by:

- Unlocking the cursor while inventory UI is visible
- Ignoring mouse-look while the UI is active
- Ensuring an `EventSystem` exists and uses `InputSystemUIInputModule`

If you implement your own controller:

- Coordinate **cursor lock state** between gameplay and UI
- Don’t read “look” input while UI is active
- Ensure the UI camera/event system setup is correct

---

## Assigning actions in the Inspector

Unity distinguishes between:

- A **binding** (e.g., `<Keyboard>/i`)
- An **InputAction** (which may have multiple bindings)
- An **InputActionReference** (a reference to an action inside an `.inputactions` asset)
- An **InputActionProperty** (either an embedded action, or a reference)

### Dragging a full action (not a binding)

To assign an action to an `InputActionProperty` field:

1. Locate your `.inputactions` asset in the **Project** window.
2. Expand it (triangle arrow).
3. Expand the **Action Map**.
4. Drag the **Action** (e.g., `ToggleInventoryUI`) onto the field.

If you drag a specific binding row from inside the Input Actions editor, Unity will often give you an `InputActionReference` that points to a single binding instead of the action. Always drag from the **Project window hierarchy** (expanded `.inputactions` asset), not from the bindings list.

### Using the object picker

If drag-and-drop is inconsistent, click the small **circle** (object picker) on the field and select the desired action reference.

---

## Recommended production approach

For production projects:

1. Create a single “Game Input Actions” asset (e.g., `GameInput.inputactions`).
2. Create a dedicated action map for ZOA (e.g., `ZOA` or `Inventory`).
3. Add actions like:
   - `ToggleInventoryUI`
   - `ToggleEquipmentUI`
   - `ToggleDebugHUD`
   - `Interact`
4. Assign those action references in the prefabs/components you use.
5. Leave `ZOAInputDefaults` as fallback only.

This gives you a stable, team-owned input contract without losing the “drop-in demo” convenience.

---

## Assembly definition references (asmdef)

If your project uses `.asmdef` files, make sure you reference the correct Input System assemblies:

- Runtime: `Unity.InputSystem`
- UI module: `Unity.InputSystem.UI`
- Editor tooling (rarely needed directly): `Unity.InputSystem.Editor`

The namespace you write in C# is `UnityEngine.InputSystem`, but **the assembly name is not** `UnityEngine.InputSystem`.