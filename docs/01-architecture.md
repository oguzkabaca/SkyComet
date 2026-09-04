# 01 — Architecture

## Overview

```
┌──────────────────────────────────────────────────────────┐
│                     Frontend (React)                     │
│  screens/  viz/  components/  stores/  lib/  theme/      │
└─────────────────────────┬────────────────────────────────┘
                          │ Tauri IPC
            invoke()  ◄───┼───►  emit() / listen()
                          │
┌─────────────────────────▼────────────────────────────────┐
│           Tauri boundary (src-tauri/src)                 │
│  commands/  +  lib.rs (setup, managed state, tick loop)  │
│  (only: parameter conversion, serde, error mapping)      │
└─────────────────────────┬────────────────────────────────┘
                          │ pure Rust calls
┌─────────────────────────▼────────────────────────────────┐
│                core/  (pure business logic)              │
│  db/ tle/ orbit/ satellite/ radio/ antenna/ analysis/    │
│  rotor/ space_weather/ telemetry/ location/              │
│  + observer.rs profile.rs sync.rs tracking.rs            │
└─────────────────────────┬────────────────────────────────┘
                          │
                     ┌────▼────┐
                     │ SQLite  │  (rusqlite, bundled)
                     └─────────┘
```

## Layer responsibilities

### `core/` — pure business logic
- Does **not** know about Tauri; `tauri::*` is never imported
- Only `std`, third-party crates, and `serde`
- Testable and callable without a running desktop shell
- Error type: each module defines its own `Error` enum via `thiserror`

### `commands/` — IPC adapter
- `#[tauri::command]` functions live here, grouped by domain:
  `catalog`, `location`, `passes`, `profile`, `rf`, `rotor`, `serial_rotor`,
  `space_weather`, `tracking`
- Single job: arguments → `core::*` call → `Result<T, String>`
- Business logic is **forbidden**. If a command exceeds 20 lines, move it into `core/`.

### `lib.rs` — application setup and push side
- Builds the Tauri app: migrations, startup bootstrap, plugin registration
- Owns the long-lived managed state handed to commands via `.manage()`:
  database handle, tracking state, TLE cache, sync coordinator, rotor connection
- Owns the Tokio tasks that push to the frontend: the 500 ms tracking tick loop,
  the startup/periodic data-refresh checks
- Declares the event-name constants so backend and frontend cannot drift silently

Transient UI state (selection, filters, theme) is held in the frontend, not in
managed Rust state.

## IPC contract

The typed wrappers live in `frontend/src/lib/ipc/`. Rust and TypeScript types are kept
in sync by hand; every command below has a wrapper there.

### Commands (frontend → backend, request/response)

```typescript
invoke<TrackingSnapshot>('get_tracking_snapshot', { norad: 25544 })
invoke<Pass[]>('list_passes', { norad: 25544, hoursAhead: 24, minElevationDeg: null })
invoke<void>('start_tracking', { norad: 25544 })
```

Forty commands are registered in total, covering catalog and TLE sync, pass search and
feasibility, RF (Doppler curve, link budget), space weather, profiles, location detection,
tracking lifecycle and the (alpha-gated) serial rotor surface.

### Events (backend → frontend, push)

| Event | Payload | Emitted by |
|---|---|---|
| `tracking_update` | live look angles, range, Doppler, pass phase | tick loop (500 ms) |
| `tracking_error` | tracking failure detail | tick loop |
| `startup_status` | bootstrap progress and outcome | startup task |
| `data_refresh` | TLE / space-weather refresh attempt result | refresh task |
| `catalog_sync` | catalog sync phase and progress | `sync_catalog` command |
| `profile_changed` | profile kind that changed | `set_profile` / `reset_profile` |
| `location_changed` | new observer location | `set_location` |

```typescript
listen<TrackingSnapshot>('tracking_update', (e) => store.update(e.payload));
listen<CatalogSyncEvent>('catalog_sync', (e) => setSyncPhase(e.payload.phase));
```

There is no REST or WebSocket layer; `invoke` and `emit` are the only channels.

### Live tracking sequence

```mermaid
sequenceDiagram
    actor Operator
    participant UI as React UI
    participant IPC as Tauri command layer
    participant Core as Rust tracking core
    participant DB as SQLite

    Operator->>UI: Start tracking a satellite
    UI->>IPC: start_tracking(norad)
    IPC->>DB: Load station and current TLE
    IPC-->>UI: Tracking accepted

    loop Every 500 ms
        IPC->>Core: Propagate satellite state
        Core-->>IPC: Az / El / Range / Range rate
        IPC-->>UI: emit tracking_update
        UI-->>Operator: Refresh operational view
    end
```

The loop copies the active target and releases shared state before propagating, and it skips
missed ticks instead of accumulating delayed updates.

## Concurrency policy

- All I/O runs in `tokio` tasks
- `core/` functions are **synchronous wherever possible**
- DB: `Mutex<Connection>` (rusqlite is already synchronous)
- Async is used only for HTTP fetches and long-running jobs
- Per-dataset single-flight guards keep startup and periodic refreshes from overlapping

## Error policy

| Layer | Error type |
|---|---|
| `core/<module>` | `thiserror` enum (`TleError`, `OrbitError`, …) |
| `core` aggregate | `anyhow::Error` (top-level combinator) |
| `commands/` | `Result<T, String>` (Tauri requirement) |
| Frontend | Promise reject → explicit error state on the screen |

`unwrap()` and `panic!` are forbidden in production code — allowed only in tests and
application setup.

## Performance targets

| Operation | Target |
|---|---|
| `get_tracking_snapshot` | < 5 ms |
| `list_passes` (24 h) | < 200 ms |
| Tick loop emit | 500 ms ± 50 ms |
| Application cold start | < 3 s |
| Frontend first render | < 500 ms |
| Catalog sync (~2 700 satellites) | < 30 s |
