# 💾 ZOA.Persistence

Package: `com.zoa.persistence`

ZOA Persistence provides save/load orchestration and a **pluggable backend** architecture so teams can choose where and how game state is stored.

---

## Key concepts

### SaveRoot

`SaveRoot` is the aggregate save model for the ZOA ecosystem, including:

- Inventories (grid and bag)
- Embedded inventories (container items)
- Equipment containers and equipped items
- Weapon mod graphs (installed attachments)

It is a pure C# model under `Runtime/Core` so it can be used outside Unity contexts (e.g., server validation or tooling).

### ZOASaveSystem (Unity)

`ZOASaveSystem` is a MonoBehaviour that:

- Builds registries (definitions, container item inventories, weapon instance lookups)
- Serializes runtime state to a `SaveRoot`
- Delegates persistence IO to the configured backend

---

## Save backends

Persistence is decoupled behind `ISaveBackend`.

### Built-in backends

- **Local file system** (JSON)
  - Intended default for single-player / local testing
- **PlayerPrefs** (debug/small-scale)
  - Useful for quick iteration, not recommended for larger saves

### Optional backends

Optional backends are designed for **server-authoritative** or tool-driven workflows. They should be treated as “integration examples” rather than a recommendation to ship DB credentials inside a client build.

- **SQLite**
- **MySQL**
- **Redis**

Availability is detected at runtime/editor-time based on whether required third-party assemblies are present.

---

## Configuration

### SaveBackendSettings

A `SaveBackendSettings` ScriptableObject selects:

- Which backend is active
- Backend-specific configuration (connection strings, filenames, redis endpoints, etc.)

Create it via:

- **Tools → ZOA → Persistence → Create Save Backend Settings Asset**

The settings are stored under Resources so they can be loaded at runtime.

### Control Center integration

If you are using the Control Center, persistence backend selection is also exposed in the **Settings/Plugins** UI:

- **Tools → ZOA → Equipment → Control Center (UITK) → Settings**

---

## Redis backend caveat (Unity + dynamic)

If your Redis backend uses the `dynamic` keyword, Unity may fail to compile it in some configurations unless the runtime binder assemblies are available. You may see compiler errors referencing:

- `Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfo.Create`

Recommended fix:

- Avoid `dynamic` entirely and use strongly typed `StackExchange.Redis` APIs
- If you must access unknown JSON shapes, deserialize into a typed POCO, `Dictionary<string, object>`, or `JsonDocument` and convert explicitly

(See **Troubleshooting**.)

---

## Security and production notes

For production deployments:

- Do not ship plaintext database connection strings in Resources for public builds.
- Prefer server-side save services and authenticated client requests.
- Version your save data and plan migrations.
- For multiplayer, ensure save/load semantics do not conflict with authoritative replication.