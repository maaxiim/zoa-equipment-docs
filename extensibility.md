# 🔌 Extensibility

ZOA is designed to be extended without modifying package source.

This section outlines the main extension points.

---

## Add a new inventory constraint

1. Create a new constraint type in your game code (Unity layer).
2. Implement the relevant constraint interface (or follow the established pattern in `ZOA.Inventory.Unity.Rules.Constraints`).
3. Expose it as a ScriptableObject so designers can configure it.
4. Add it to an `InventoryRuleSetDefinition`.

Constraints should:
- Be deterministic (especially for multiplayer)
- Return clear rejection reasons (used by debug HUD/UI)

---

## Add a new inventory shape

Current shapes:
- Grid
- Bag

To add another shape (e.g., “tetris bag” with custom packing rules):

1. Define a new `InventoryShapeKind`
2. Implement a shape-specific state model under Core
3. Extend operations to handle the new shape kind
4. Extend save/load models to serialize it
5. Extend UI views if needed

---

## Add a networking backend

Implement:
- `INetworkBackend`
- `INetworkBackendProvider`

Register your provider:
- In an initialization step (e.g., `[RuntimeInitializeOnLoadMethod]`)
- Or from a bootstrap MonoBehaviour in your game

Use reflection sparingly:
- ZOA uses reflection to avoid hard dependencies *in the packages*.
- Your game can use strong references because it controls its own dependency graph.

---

## Add a save backend

Implement `ISaveBackend`.

Then either:
- Register it directly with `SaveBackendRegistry.Register(...)`
- Or create a provider pattern similar to the built-in ones, enabling optional activation if assemblies exist

For database backends:
- Avoid storing credentials in Resources for shipped builds.
- Consider a secure configuration injection step.

---

## Extend weapon modding

Add new attachment behaviours by:
- Adding fields to your `AttachmentDefinition` (Unity)
- Adding application logic in your game (stats, visuals, recoil, etc.)

ZOA weapon modding is intentionally minimal and focuses on:
- Compatibility
- Mount point graph state
- Install/detach operations