# 03 — Database

## Technology choice

- **SQLite** (rusqlite, `bundled` feature)
- Synchronous, single file, ideal for a Tauri desktop app
- `sqlx` brings async but complicates Tauri state → rejected (ADR 0002)
- `bundled` = SQLite compiled into the binary; no installation required on the user's machine

## Database location

### Development
```
<repo_root>/dev-data/skycomet.db
```
- In `.gitignore`
- Used in `cargo tauri dev` mode
- Selected via `cfg!(debug_assertions)`

### Production
Resolved via the Tauri `app_data_dir()` API:

| OS | Path |
|---|---|
| Windows | `C:\Users\<user>\AppData\Roaming\com.skycomet.app\skycomet.db` |
| macOS | `~/Library/Application Support/com.skycomet.app/skycomet.db` |
| Linux | `~/.local/share/com.skycomet.app/skycomet.db` |

If the folder does not exist, it is **created on application start** (`fs::create_dir_all`).

### Resolver shape
```rust
pub fn resolve_db_path(app_data_dir: Option<PathBuf>) -> DbResult<PathBuf> {
    if cfg!(debug_assertions) {
        // Anchor the dev DB on the workspace root so `cargo tauri dev`
        // (CWD = src-tauri) and root-level tooling point at the same file.
        let manifest_dir = PathBuf::from(env!("CARGO_MANIFEST_DIR"));
        let workspace_root = manifest_dir.parent().map(PathBuf::from).unwrap_or(manifest_dir);
        Ok(workspace_root.join("dev-data").join("skycomet.db"))
    } else {
        app_data_dir
            .map(|dir| dir.join("skycomet.db"))
            .ok_or(DbError::AppDataDirUnavailable)
    }
}
```

### Connection pragmas

Set on every open:

```
PRAGMA journal_mode  = WAL      -- concurrent reads while a sync writes
PRAGMA synchronous   = NORMAL   -- FULL is unnecessary for a desktop app
PRAGMA foreign_keys  = ON       -- referential integrity is enforced, not assumed
```

## Migration policy

### Rules

1. Every migration is **idempotent**: running the same script twice does not error
   (`CREATE TABLE IF NOT EXISTS`, guarded `ALTER`).
2. Migrations are written with a **sequence number**: `0001_metadata`, `0002_satellites_tle`, …
3. Migrations are **never deleted**, only added. No rollback (once shipped to production).
4. The `schema_migrations` table is the applied-version ledger; the current version is
   also mirrored into `system_metadata.schema_version` for cheap inspection.
5. On startup the current version is read and every later migration is applied in order,
   each inside its own transaction.

### Migration list

| Version | Tables created |
|---|---|
| 0001 | `system_metadata` |
| 0002 | `satellites_tle` |
| 0003 | `satellites`, `satellite_frequencies` |
| 0004 | `profiles` |
| 0005 | `telemetry_observations`, `telemetry_frames` |
| 0006 | `space_weather_snapshots`, `space_weather_forecasts` |

`schema_migrations` itself is created by the runner before any migration is applied.

### Runner contract
```rust
fn run_migrations_slice(conn: &Connection, migrations: &[(u32, &str)]) -> DbResult<u32> {
    // 1. create schema_migrations (if missing)
    // 2. read the highest applied version, default to 0
    // 3. apply every later migration in order, one transaction each
    // 4. record the version in schema_migrations after each success
    // 5. return the final version
}
```

## Connection management

- **Single shared connection:** `Mutex<Connection>`, handed to commands through Tauri
  `manage()`
- No connection pool **for now** — single user, single window
- If sync becomes a bottleneck, move to **one** writer + **one** reader connection

### Lock discipline
- **Do not perform HTTP fetches** while holding the lock
- **Do not emit** while holding the lock
- Keep the lock scope as narrow as possible; release automatically at the end of the block

## Write safety

Refreshes are non-destructive by construction: a dataset is fully fetched and validated
before anything is written, the apply step runs as one transaction, and a rejected
response (empty, HTML, parser-refused, or older than what is stored) leaves the existing
rows untouched. The `tests/db_safety.rs` suite is the regression gate for this: it asserts
that a malformed payload cannot destroy stored user data.

## Backup

- Development: `dev-data/` is already gitignored; a manual copy is enough
- Production: the DB is a single file under the application-data directory and can be
  copied while the app is closed. There is no in-app export command yet.

## Performance notes

- For heavy TLE updates use **INSERT OR REPLACE**
- For a full catalog sync, bulk-insert inside a single transaction
- Startup does not re-parse the bundled catalog snapshot once the database is populated

## Data-durability guarantees

| Data | Where |
|---|---|
| Satellite catalog (TLE, frequencies) | SQLite (`satellites`, `satellite_frequencies`, `satellites_tle`) |
| Observer location | SQLite (`system_metadata` key/value entry) |
| Radio / antenna / rotor / operator profiles | SQLite (`profiles`) — one row, JSON payload |
| Space weather snapshot and forecast | SQLite (`space_weather_*` tables) |
| Sync freshness, last attempt and last error | SQLite (`system_metadata`) |
| Active satellite selection | SQLite (`system_metadata`, key `active_norad`) |
| UI preferences (theme) | Frontend `localStorage` |
| Logs | `tracing` subscriber → process stdout; there is no log file and nothing is logged to the DB |
