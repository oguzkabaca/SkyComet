<div align="center">

<img src="frontend/src/assets/skycomet-mark.png" alt="SkyComet logo" width="88">

# SkyComet

### Plan the pass. Validate the link. Track with confidence.

SkyComet is a desktop ground-station workspace for amateur radio satellite operators.
It brings pass prediction, live tracking, RF analysis, space-weather context and rotor
control into one focused application.

[![CI](https://github.com/oguzkabaca/SkyComet/actions/workflows/ci.yml/badge.svg)](https://github.com/oguzkabaca/SkyComet/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/oguzkabaca/SkyComet?include_prereleases&label=release)](https://github.com/oguzkabaca/SkyComet/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f.svg)](LICENSE)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D4.svg)
![Built with Rust and Tauri](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri-24C8DB.svg)

<br>

![Quick Track during a live pass of CUTE-1: polar sky track, live azimuth and elevation, range and range rate, and Doppler-corrected receive frequency](docs/assets/quick-track.png)

<sub>Quick Track, mid-pass. CUTE-1 at 49.2° elevation and 1 034 km — the CW beacon's receive
frequency is corrected by +3.370 kHz from a −2.31 km/s range rate, and the ground map draws the
footprint over the station.</sub>

</div>

---

## The question SkyComet answers

Working a satellite usually means moving between a prediction website, a Doppler note, a
link-budget spreadsheet, a space-weather page and rotor software — then reconciling them by
hand, minutes before AOS. SkyComet keeps that in one place and answers the only question that
matters at the operating desk:

> **Is this pass worth tracking, and is the station ready for it?**

| Plan | Evaluate | Track |
|---|---|---|
| Every useful pass on one timeline. | Geometry, RF margin, weather risk and rotor feasibility. | Live azimuth, elevation, range, Doppler and rotor state. |

## One pass, four screens

The screenshots below follow a single real pass — OSCAR 7 (AO-7), 19:32 → 19:53, 47.4° maximum
elevation — from finding it, through checking its geometry and its link, to the readiness verdict.

| | |
|:---:|:---:|
| ![Pass Planner showing 59 passes across 52 satellites on a shared six-hour timeline, with a detail panel for the selected pass](docs/assets/pass-planner.png) | ![Satellite Passes showing the AO-7 sky track and eight scored passes in the next 24 hours](docs/assets/satellite-passes.png) |
| <sub>**Pass Planner** — 59 passes across 52 satellites on one timeline. Overhead passes stand out; the detail panel carries the sky track, window, azimuths and rotor verdict.</sub> | <sub>**Satellite Passes** — one satellite in depth. AO-7's next window rises at 180° and sets at 338°, peaking at 47.4° over 21m 42s.</sub> |
| ![RF Planner showing a link margin of +18.8 dB, a Doppler span of +2.76 to −2.73 kHz and the full Doppler tuning curve](docs/assets/rf-planner.png) | ![Operator Brief showing a readiness score of 95 out of 100 with the contributing factors listed](docs/assets/operator-brief.png) |
| <sub>**RF Planner** — the same pass as a receiver plan: +18.8 dB margin, a ±2.7 kHz Doppler span, and tune-high → centre → tune-low frequencies for AOS, TCA and LOS.</sub> | <sub>**Operator Brief** — one number. Elevation, pre-position time, the 18.8 dB RF margin, a G0 geomagnetic field and rotor feasibility collapse into 95/100.</sub> |

![Satellite catalog showing OSCAR 7 with its full transponder list and a ground track over plus or minus 50 minutes](docs/assets/catalog.png)

<sub>**Catalog** — around 2 700 amateur satellites with status, transmitter profiles and an
offline-capable ground track. OSCAR 7 has been in orbit since 1974 and still carries active
transponders.</sub>

## What you can do

- **Quick Track** — pick a visible, favorite or planned satellite and run software-only or
  rotor-assisted tracking from one operational screen.
- **All-sky Pass Planner** — read the next 24 hours as a satellite-by-satellite schedule,
  filter by pass quality and queue the passes you intend to work.
- **Single-satellite analysis** — pass windows, polar sky tracks, quality scores and rotor
  feasibility for one target.
- **RF Planner** — turn a catalog or custom frequency into a Doppler tuning curve, AOS/TCA/LOS
  guidance and a complete downlink link-budget verdict.
- **Live satellite state** — azimuth, elevation, range, range rate, altitude and pass phase on a
  500 ms tracking loop.
- **Catalog and map** — browse the SatNOGS amateur-radio catalog, inspect radio profiles and
  follow ground tracks on an offline-capable world map.
- **Space weather** — NOAA/SWPC geomagnetic risk on the same decision surface as the pass.
- **Rotor operations** — generic Az-El, Az-only or El-only profiles with slew, flip and
  pre-position analysis. (GS-232 serial hardware control ships disabled in the alpha channel
  pending physical verification.)
- **Operator Brief** — pass geometry, RF margin, space weather and rotor feasibility as one
  readiness score.

## Download

The current release channel is **alpha** (see [CHANGELOG.md](CHANGELOG.md)). Grab the Windows
NSIS installer from the
[latest GitHub Release](https://github.com/oguzkabaca/SkyComet/releases/latest); installed apps
check the same Releases feed for signed self-updates.

> **Alpha channel note:** physical rotor control (serial GS-232) is disabled in alpha builds
> until it has been verified against real hardware. Rotor *analysis* — Operator Brief, pass
> feasibility and rotor profiles — works fully; only the hardware-drive surface is gated off.

## A session, end to end

```mermaid
flowchart LR
    A["Choose a pass"] --> B["Check geometry"]
    B --> C["Validate RF margin"]
    C --> D["Review weather and rotor"]
    D --> E{"Ready?"}
    E -->|Yes| F["Track the satellite"]
    E -->|No| G["Choose the next opportunity"]
```

1. **Set the station** — save your observer location and station profile in Settings.
2. **Refresh orbital data** — run Catalog sync once while you have a connection.
3. **Choose the opportunity** — scan the all-sky schedule, or inspect one satellite in depth.
4. **Validate the station** — check RF margin, space weather and rotor feasibility.
5. **Prepare the target** — add the pass to the plan and open it from Quick Track.
6. **Track** — start software tracking, or enable rotor-assisted tracking when hardware is ready.

SkyComet stays useful offline once its embedded catalog is installed; network sync refreshes
satellite metadata, TLE data and space weather when a connection is available. No API key or
`.env` file is required for the core pass-planning, RF and tracking workflow.

## Why it is built this way

**Decision-first, not data-first.** SkyComet does not stop at drawing an orbit. It connects pass
geometry to the rest of the station: the selected radio mode, expected Doppler, antenna and feed
losses, space-weather conditions and the rotor's real movement limits — which is why the same
pass reads as *18.8 dB of margin* and *95/100 ready* rather than as four disconnected numbers.

**Built for the operating desk.** The interface separates selection, ready, calculating and
result states, so the operator sees the next useful action instead of an empty chart. Planned
passes move directly into Quick Track, and RF profiles move directly into tuning guidance.

**A local desktop application.** The production target is a single Windows executable. Python and
Node.js are not required at runtime, there is no local web server or sidecar process, and
operational data stays in a local SQLite database.

## Project status

SkyComet is a **development preview**. The software workflow is feature-complete and is refined
through live Windows/WebView2 operation.

| Area | Current evidence | Status |
|---|---|---|
| Rust behavior | 326 unit + 5 database-safety + 2 integration tests | Verified in CI |
| Frontend behavior | 83 Vitest tests, ESLint and a typechecked production build | Verified in CI |
| Numeric models | Canonical sanity values and regression tests | Verified |
| Windows/WebView2 | Continuous development and live operator review | Verified |
| macOS and Linux | No maintained build or manual validation yet | Unverified |
| Physical GS-232 rotor | Mock-transport and protocol tests only | Disabled in alpha builds |

Formulas, constants, tolerances and sanity values live in
[the calculation canon](docs/calculations.md).

### Known limitations

- **New high-numbered catalog objects are not ingested yet.** CelesTrak has moved past 99 999
  NORAD catalog identifiers, and the legacy three-line TLE format cannot represent the new
  objects. Migrating the ingest path to OMM (JSON/CSV) is the next data-layer task; until then
  recently catalogued satellites may be missing from TLE refreshes.
- **Windows only.** There is no maintained macOS or Linux build.
- **Serial rotor hardware control is gated off** in alpha builds (see [Download](#download)).
- **Dates and times follow the operating system's locale**, while the interface itself is
  English.

## Architecture

SkyComet is built with **Rust, Tauri v2, React and TypeScript**.

```mermaid
flowchart TB
    subgraph APP["SkyComet desktop application"]
        UI["React + TypeScript UI"]
        IPC["Tauri invoke / emit boundary"]
        CORE["Rust core<br/>Orbit · RF · Sync · Rotor"]
        DB[("SQLite runtime state")]
        ROTOR["GS-232 serial rotor"]
        UI <--> IPC
        IPC --> CORE
        CORE <--> DB
        CORE --> ROTOR
    end

    SOURCES["CelesTrak · SatNOGS · NOAA/SWPC"] -->|"refresh when online"| CORE
```

The core does not depend on Tauri. The frontend reaches the backend only through typed `invoke`
calls and `emit` events — there is no REST or WebSocket layer. Tracking updates are pushed on a
500 ms loop that copies the active target, releases shared state before propagation and skips
missed ticks instead of accumulating delayed ones.

| Layer | Technology | Responsibility |
|---|---|---|
| Desktop shell | Tauri v2 | Native window, lifecycle, IPC and packaging |
| Core | Rust | Orbit propagation, RF analysis, synchronization and rotor logic |
| Interface | React 19 + TypeScript | Operator workflows, state and visualizations |
| Data | SQLite (rusqlite, bundled) | Station settings, catalog data, TLEs and runtime metadata |
| Realtime | Tauri `emit` events | 500 ms tracking updates without a local web service |
| External data | CelesTrak, SatNOGS, NOAA/SWPC | Refreshable public orbital, radio and weather data |

Read the [architecture](docs/01-architecture.md), [database policy](docs/03-database.md),
[code conventions](docs/04-conventions.md) and [decision records](docs/decisions/) for detail.

## Development

Prefer the [installer](#download) unless you are changing the code. To build on Windows, install:

- [Rust](https://www.rust-lang.org/tools/install) **1.95.0** (pinned in `rust-toolchain.toml`)
- [Node.js](https://nodejs.org/) **22.12.0** and npm (pinned in `.nvmrc`)
- [Tauri CLI v2](https://v2.tauri.app/start/prerequisites/)
- Visual Studio 2022 Build Tools, Windows SDK and WebView2 Runtime

```powershell
git clone https://github.com/oguzkabaca/SkyComet.git
cd SkyComet

npm ci --prefix frontend
cargo install tauri-cli --version "^2"

cargo tauri dev     # development mode with hot reload
cargo tauri build   # release executable + Windows installer bundles
```

`cargo tauri build` writes the executable and installers under
`src-tauri/target/release/bundle/`. Release builds embed the frontend, the catalog snapshot and
the application resources; no Python, Node.js or sidecar service ships with the product.

Development data is stored in `./dev-data/skycomet.db`; production data lives in the operating
system's application-data directory (see [the database documentation](docs/03-database.md)).

### Quality gate

The same commands CI runs ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)):

```powershell
cd src-tauri
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test --no-fail-fast

cd ../frontend
npx tsc --noEmit
npm run lint
npm test
npm run build
```

A weekly [security audit workflow](.github/workflows/audit.yml) runs `cargo audit` and
`npm audit` against the lockfiles.

## Documentation

| Document | Covers |
|---|---|
| [Architecture](docs/01-architecture.md) | Layer boundaries, the IPC contract and the event surface |
| [Database](docs/03-database.md) | Runtime paths, migrations, write safety and persistence policy |
| [Conventions](docs/04-conventions.md) | Rust, TypeScript, encoding and repository standards |
| [Calculations](docs/calculations.md) | Numeric formulas, constants, tolerances and sanity values |
| [Decision records](docs/decisions/) | Significant architectural choices and their rationale |

## Roadmap

The numbered implementation phases are complete; SkyComet now evolves through focused product
sprints. Current priorities:

- migrate TLE ingest to OMM (JSON/CSV) so catalog identifiers above 99 999 are supported;
- validate GS-232 control against a physical Yaesu G-5500-class rotator and re-enable it in
  release builds;
- iterate the alpha channel toward a stable 0.1.0;
- expand custom RF-profile and generic rotor-profile editing;
- keep refining the operating surface from live pass workflows;
- evaluate macOS and Linux only once the Windows release path is stable.

Roadmap items are directional rather than release promises. Deferred technical decisions are
re-evaluated when their operational or hardware trigger becomes real.

## Troubleshooting

| Symptom | Check |
|---|---|
| No satellites or passes appear | Set a station location, connect once and run Catalog sync to refresh TLE data. |
| RF plan cannot be computed | Choose an RF profile, or enter a valid custom downlink frequency. |
| A saved RF profile is rejected after a catalog sync | Transmitter records changed upstream; select the profile again. |
| Rotor controls remain unavailable | Physical rotor control is disabled in alpha builds (see [Download](#download)); rotor analysis still works. |
| `cargo tauri` is not recognized | Install Tauri CLI v2 with `cargo install tauri-cli --version "^2"`. |
| Frontend build rejects Node.js | Use the version pinned in `.nvmrc` — currently Node.js 22.12.0. |

For reproducible bugs and feature requests, open a
[GitHub issue](https://github.com/oguzkabaca/SkyComet/issues/new/choose) with the affected screen,
expected behavior, actual behavior and relevant logs. Do not include API keys, private station
details or serial-device identifiers in public reports.

Suspected vulnerabilities go through the private channel described in
[SECURITY.md](SECURITY.md), not through a public issue.

## Data sources

- Orbital elements: [CelesTrak](https://celestrak.org/)
- Satellite and transmitter metadata: [SatNOGS](https://satnogs.org/) (CC BY-SA 4.0)
- Space weather: [NOAA Space Weather Prediction Center](https://www.swpc.noaa.gov/)
- World map vectors: [Natural Earth](https://www.naturalearthdata.com/) 110m data, public domain

SkyComet embeds a catalog snapshot so the first useful session does not depend on a successful
network request. Refreshed data remains subject to the availability and terms of its source.

## Contributing

Issues and focused pull requests are welcome. Keep changes aligned with the existing
architecture, include tests for behavior changes, and update `docs/calculations.md` in the same
commit whenever a formula, constant or numeric tolerance changes.

## Author and license

Created and maintained by **Oğuz Kabaca**. Released under the [MIT License](LICENSE).

Copyright © 2026 Oğuz Kabaca.
