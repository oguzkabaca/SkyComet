# 04 — Code Standards and Working Conventions

## Encoding

- **UTF-8, no BOM, LF line endings**
- Enforced by `.gitattributes`
- Mixed encodings produce mojibake that survives into shipped binaries — zero tolerance
- PowerShell scripts are the exception: CRLF (Windows)

## Language and naming

- **Comments:** English (public repository)
- **Identifiers (functions, structs, variables):** English required
- **Commit messages:** English
- **File names:** snake_case (Rust), PascalCase (React components)

## Rust style

### Format
```bash
cargo fmt                     # before every commit
cargo clippy -- -D warnings   # warning = error
```

### Prohibitions
- `unwrap()` and `expect()` are **forbidden** in production code
  - Exceptions: application setup in `lib.rs`/`main.rs`, doc tests, unit tests
- `panic!` is forbidden
- `unsafe` is forbidden (write an ADR if needed)
- `as` cast: prefer `TryFrom` for integer conversions
- Magic numbers are forbidden: a named `const` plus a line in
  [`docs/calculations.md`](calculations.md), in the same commit

### Module boundaries
- A single file over 400 lines → split it
- A module over 6 files → create a submodule
- Minimum `pub`: prefer `pub(crate)` unless wider visibility is required

### Error handling
```rust
// core/<module>/error.rs
#[derive(thiserror::Error, Debug)]
pub enum TleError {
    #[error("invalid checksum on line {line}")]
    Checksum { line: u8 },
    #[error("network error: {0}")]
    Network(#[from] reqwest::Error),
}

// top level (commands/)
#[tauri::command]
async fn fetch_tle() -> Result<Vec<Tle>, String> {
    core::tle::fetch().await.map_err(|e| e.to_string())
}
```

### Trait policy
- A trait is written only once **2+ implementations** exist
- Legitimate example: `RotorBackend` (simulator + serial transport)
- Illegitimate example: a `TleFetcher` trait for a single HTTP implementation

An interface written for one implementation is indirection without abstraction: it costs a
file, a mock and a layer of indirection, and it buys nothing until the second implementation
actually arrives.

## TypeScript style

### Format
- Prettier defaults + 2 spaces
- ESLint strict
- `any` is **forbidden** — use `unknown` + narrowing

### Type synchronization
Rust ↔ TypeScript types are kept in sync **by hand** in `frontend/src/lib/ipc/`. Automatic
generation (`ts-rs`) has not been adopted; if the manual surface starts drifting, that is
the trigger to reconsider it with an ADR.

### Component rules
- One component per file
- A component over 300 lines → split it
- State escalates in order: `useState` → React context (`src/stores/`) → a dedicated store
  library only if context stops being enough. No external state library is used today.

## Test discipline

### Rust
- At least one unit test per `pub fn`
- Integration tests for modules with I/O (the `tests/` folder)
- `tests/db_safety.rs` is the user-data safety gate: a malformed or hostile payload must
  never destroy stored data

### Frontend
- Vitest covers pure logic (scoring, caching, formatting, RF derivation) and the
  screen-contract tests that assert rendered control structure and accessibility
  attributes
- Full visual verification is still done by running the app

## Commit discipline

### Message format
```
<scope>: <short summary>

<optional body>
```

`<scope>` examples: `tle`, `orbit`, `db`, `ui`, `ci`, `docs`

### Examples
```
tle: add checksum validation for line 1
orbit: fix TEME to ECEF rotation matrix
db: add migration 0003 for satellite catalog
ui: extract polar plot from pass planner screen
```

### Rules
- One focused topic per commit
- `--no-verify` is forbidden (hooks are serious)
- Force-pushing `main` is forbidden

## File organization

### Typical `core/<module>/` layout
```
core/tle/
  mod.rs          ← pub use, module entry
  error.rs        ← TleError enum
  fetcher.rs      ← HTTP
  parser.rs       ← line parsing
  validator.rs    ← checksum, epoch
  repo.rs         ← DB CRUD
  types.rs        ← TleRecord, TleStatus
```

### `commands/` layout
```
commands/
  mod.rs          ← #[tauri::command] re-export
  catalog.rs   location.rs   passes.rs    profile.rs
  rf.rs        rotor.rs      serial_rotor.rs
  space_weather.rs           tracking.rs
```

## Performance discipline

- Spans via `tracing`: annotate heavy functions with `#[instrument]`
- Performance regressions are caught against a recorded baseline (cold start is measured
  and logged at startup), not against a feeling
- Measure memory after a 5-minute tick loop; fix any leak

## Dependency policy

### Adding a crate
- Write an ADR when adding a new crate (`docs/decisions/NNNN-<name>.md`)
- Prefer: active maintenance, popularity, pure Rust
- `cargo audit` and `npm audit` run in CI on every lockfile change and weekly
  ([`.github/workflows/audit.yml`](../.github/workflows/audit.yml))

### Frontend packages
- Before adding a package, ask whether the existing toolkit can do it
- The production bundle is checked after each build; unexplained growth is a review trigger

## Antipatterns we avoid

| Antipattern | Why we avoid it |
|---|---|
| One god object wiring every dependency | Single point of failure, nightmare to change |
| A trait/interface per module with one implementation | Indirection without abstraction |
| A local HTTP or WebSocket layer inside the desktop app | `invoke` + `emit` already solve all of it |
| Deep directory hierarchies | `core/<module>` + `commands/` is enough |
| Business logic in the IPC adapter | Makes `core/` untestable in isolation |
| Non-English identifiers and mixed encodings | Encoding pain in a public repository |
