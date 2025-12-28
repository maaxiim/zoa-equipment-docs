# 🌐 ZOA.Networking

Networking support is designed into **ZOA Foundation** so that higher-level packages (inventory/equipment/weapon modding) can be multiplayer-ready without coupling to a single networking product.

The design goals are:

- Support **single-player / offline** with zero networking dependencies
- Support **multiplayer** with a networking library your studio already uses
- Keep ZOA core contracts stable by avoiding external networking types in public APIs

---

## Core contracts

### `INetworkBackend`

`INetworkBackend` is the minimal contract used by ZOA systems to:

- Identify the local role (**Server / Client / Host / Offline**)
- Publish and subscribe to replicated events
- Route authoritative operations (server decides; clients request)

The intent is to keep “who is authoritative?” decisions centralized and consistent.

### `INetworkBackendProvider`

Providers are adapter factories responsible for:

- Determining availability (is the 3rd-party library installed?)
- Constructing the concrete backend instance

---

## Built-in adapters

ZOA ships out-of-the-box adapters for:

- **Netcode for GameObjects (NGO)**
- **Netick**

Adapters are typically detected via reflection so the base packages do not hard-require these libraries unless installed.

If neither library is installed (or selected), ZOA falls back to an **offline/local backend**.

---

## Configuration

### `NetworkSettings`

A `NetworkSettings` asset selects the active backend.

Create it via:

- **Tools → ZOA → Foundation → Networking → Create NetworkSettings**

It is stored under `Resources` so runtime systems can load it automatically.

### Control Center

If you are using the Control Center, network backend selection is also exposed through the **Settings/Plugins** UI:

- **Tools → ZOA → Equipment → Control Center (UITK) → Settings**

---

## Integration approach

Most projects converge on one of these patterns:

### Client-authoritative (fast prototyping)

- The client directly mutates inventory/equipment and broadcasts changes
- Fast to build, not secure
- Not recommended for competitive or economy-driven games

### Server-authoritative (recommended)

- Clients submit inventory/attachment operations as requests
- Server validates:
  - item existence and ownership
  - constraint rules (weight, tags, slot type)
  - mount point compatibility
- Server replicates the approved resulting state (or events)

This architecture aligns well with ZOA’s “IDs + runtime instances” approach.

---

## Writing your own adapter

To integrate another library (Mirror, FishNet, Photon, etc.):

1. Create a new assembly (preferably in your game codebase, not in ZOA packages).
2. Implement `INetworkBackend`.
3. Implement `INetworkBackendProvider`.
4. Register it with `NetworkBackendRegistry.Register(...)`.
5. Provide a stable backend id string that can be stored in `NetworkSettings`.

This keeps ZOA packages stable while giving you full control over transport and replication strategy.