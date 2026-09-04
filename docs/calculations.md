# Calculations Reference

The canonical reference for every numeric calculation, formula, constant, and tolerance in SkyComet.
It exists to isolate magic numbers out of the code, to keep a single interpretation of each formula,
and to make future regression/verification work easier.

> Canon rule: if a formula is **written here**, the code must match it; if it exists in the code but
> **not here**, it is either added here or removed from the code.

## 1. How this document works

Each calculation block contains these fields:

```md
### <Short name>

- **Purpose:** one sentence.
- **Input:** name (unit).
- **Output:** name (unit).
- **Formula:** plain ASCII math (not LaTeX). A code block if multi-line.
- **Constants/Parameters:** a table or list, with source/rationale.
- **Tolerance:** expected accuracy + upper bound.
- **Source:** book/equation no., RFC, software docs.
- **Verification:** date — method — result.
- **Added:** F<n>. **Status:** active | replaced | removed.
```

When a formula, constant, or tolerance changes, this document is updated **in the same commit** as the
code change. A retired formula is tagged (`> Status: removed (F-N)`) rather than deleted.

### Identifier legend

Some entries carry short identifiers from SkyComet's development history:

| Prefix | Meaning |
|---|---|
| `F0`–`F9` | The numbered implementation phases the project was built in. All are complete; the label records **when** a formula entered the codebase, not a current work item. |
| `M0`–`M9` | Sequential milestones inside one sprint. Where they appear, the ADR that introduced them defines them (for example ADR 0013 for the Quick Track redesign). |
| `K1`–`K7` | Numbered decision points **within a single ADR** — resolved by reading the headings of that same document. |
| `B-0NN` | Backlog entries. The backlog is part of the development workflow and is not published in this repository, so these are references to deferred work rather than links. |


`F<n>` is provenance only: it names the implementation phase in which an entry was introduced.
The numbered phases are complete; the label is kept so the change history of a formula stays
readable, and it carries no meaning for the current behavior of the code.

### Boundary

- This document is the **canon**, not a place for deep conceptual exposition.
- A formula is kept in one place only — copying a formula into another document is forbidden; a
  reference such as "see `docs/calculations.md` §N" is enough.

---

## 2. General constants

| Symbol | Value | Unit | Source |
|---|---|---|---|
| WGS84 a (semi-major axis) | 6 378 137.0 | m | NIMA TR8350.2 |
| WGS84 f (flattening) | 1 / 298.257223563 | — | NIMA TR8350.2 |
| WGS84 e² | 2f − f² | — | derived |
| GM (Earth) | 3.986004418 × 10¹⁴ | m³/s² | EGM2008 |
| ω_⊕ (Earth rate) | 7.2921150 × 10⁻⁵ | rad/s | IERS |
| Light speed c | 299 792 458 | m/s | SI |
| Boltzmann k_B | 1.380649 × 10⁻²³ | J/K | SI 2019 redefinition |
| T_0 reference noise temperature | 290 | K | ITU-R / IEEE noise-figure convention |
| Thermal noise floor (kT_0, 1 Hz, 1 mW ref) | −174 | dBm/Hz | `10·log10(k_B · T_0 · 1 / 1 mW)` derived; used in §6.6 |
| 1 AU | 1.49597870700 × 10¹¹ | m | IAU 2012 |
| Vallado JD epoch | 2451545.0 (J2000.0) | day | Vallado eq. 3-42 |

> If a symbol is needed across multiple files, put the Rust constant in `core/constants.rs` and link
> the code to the line here.

---

## 3. Phase–calculation mapping

| Phase | Domain | Section |
|---|---|---|
| F1 | DB keys (no calculations) | — |
| F2 | TLE, SGP4, coordinate transforms | §4 |
| F4 | Pass planner (AOS/LOS/TCA, score) | §5 |
| F5 | Ground track, dateline split, equirectangular, frequency mapping, catalog search | §7 |
| F6 | Doppler, FSPL, link budget, antenna off-axis pattern, pol mismatch | §6 |
| F7 | Space weather risk label (Kp/G-scale), stale threshold, telemetry liveness | §9 |
| F8 | Generic rotor: quantization/deadband, peak angular rate + feasibility, overlap-aware az-wrap, flip, pre-position, brief score | §8 |
| F9 | Serial transport constants (SerialRotor) | §8.9 |
| Sprint 2026-07 (settings redesign) | Location detection network constants | §10 |
| Sprint 2026-07 (settings redesign) | Observer site geometry (horizon, GEO belt, grid locator) | §11 |
| Sprint 2026-07 (Quick Track) | Live tracking snapshot enrichment (range-rate, altitude, pass phase) | §12 |

---

## 4. F2 — Orbit propagation & coordinates

### TLE epoch decoding

- **Purpose:** convert the "YYDDD.dddddddd" field in TLE line 1, columns 19–32, to a UTC `DateTime`.
- **Input:** epoch_field (string).
- **Output:** epoch (UTC DateTime).
- **Formula:**
  ```
  yy = int(field[0..2])
  year = (yy < 57) ? 2000 + yy : 1900 + yy
  doy_frac = float(field[2..])
  day_of_year = floor(doy_frac)          // 1-based
  seconds_into_day = (doy_frac - day_of_year) × 86400
  ```
- **Constant:** the "57 threshold" — a NORAD convention (no pre-Sputnik dates map to the 2000s).
- **Tolerance:** microsecond level.
- **Source:** Vallado §3.2.
- **Verification:** F2 unit test, fixture ISS TLE 2024-01-01.
- **Added:** F2. **Status:** active.

### SGP4 propagation

- **Purpose:** TEME position and velocity at time t from TLE elements.
- **Input:** elements (TLE), t (UTC).
- **Output:** position TEME (km), velocity TEME (km/s).
- **Formula:** the `sgp4` crate; internal algorithm Hoots-Roehrich 1980 + Vallado revisions.
- **Tolerance:** for LEO over short spans, 1–3 km/day drift, below the F2 az/el tolerance (< 0.5°).
- **Source:** Vallado et al. 2006, "Revisiting Spacetrack Report #3".
- **Verification:** ISS vs N2YO, difference < 0.5° (2026-05-27).
- **Added:** F2. **Status:** active.

### Julian date (Gregorian calendar → JD)

- **Purpose:** convert a UTC civil date-time to the Julian Date the GMST formula consumes.
- **Input:** UTC `DateTime` (Gregorian calendar).
- **Output:** `jd` (day, continuous count since 4713 BC Jan 1.5).
- **Formula (Meeus "Astronomical Algorithms" eq. 7.1, Gregorian branch):**
  ```
  if month ≤ 2: year -= 1, month += 12
  A = floor(year / 100)
  B = 2 - A + floor(A / 4)                    // Gregorian leap correction
  jd0 = floor(365.25 · (year + 4716))
      + floor(30.6001 · (month + 1))
      + day + B - 1524.5
  jd  = jd0 + (hour + minute/60 + second/3600) / 24
  ```
- **Constants:** `4716`, `30.6001`, `1524.5`, `B` — Meeus calendar-arithmetic constants; valid for
  all Gregorian dates (every date this app sees is far past the 1582 switchover).
- **Tolerance:** exact at the double-precision level for the century around J2000.
- **Source:** Meeus, "Astronomical Algorithms" 2nd ed., eq. 7.1; equivalent to Vallado Algorithm 14.
- **Verification:** unit test `julian_date_j2000_anchor` — 2000-01-01 12:00 UTC → 2 451 545.0.
- **Code:** `core/orbit/coordinates.rs::julian_date`.
- **Added:** F2 (backfilled into the canon 2026-07-12 audit). **Status:** active.

### GMST (Greenwich Mean Sidereal Time)

- **Purpose:** convert UT1 to the TEME→ECEF rotation angle.
- **Input:** jd_ut1 (Julian Date UT1).
- **Output:** gmst (rad, [0, 2π)).
- **Formula (Vallado eq. 3-45, degree form):**
  ```
  T = (jd - 2451545.0) / 36525.0           // Julian centuries
  gmst_deg = 280.46061837
           + 360.98564736629 · (jd - 2451545.0)
           + 0.000387933 · T²
           - T³ / 38_710_000.0
  gmst_rad = ((gmst_deg mod 360) + 360) mod 360) · π / 180
  ```
- **Constants:**
  - `280.46061837` degrees — GMST at J2000.0.
  - `360.98564736629` degrees/day — sidereal-day rotation rate.
  - Vallado §3.5.
- **Tolerance:** milliarcsecond level; more than enough for amateur radio.
- **Source:** Vallado "Fundamentals of Astrodynamics and Applications" eq. 3-45.
- **Notes:** there is an equivalent in seconds form (`67310.54841 + ...`); the code uses the degree form (`core/orbit/coordinates.rs::gmst_radians`).
- **Added:** F2. **Status:** active.

### TEME → ECEF

- **Purpose:** convert a position in the TEME frame to ECEF.
- **Input:** r_teme (km), gmst (rad).
- **Output:** r_ecef (km).
- **Formula:** rotation by −gmst about the Z axis.
  ```
  r_ecef.x =  cos(gmst)·r_teme.x + sin(gmst)·r_teme.y
  r_ecef.y = -sin(gmst)·r_teme.x + cos(gmst)·r_teme.y
  r_ecef.z =  r_teme.z
  ```
- **Notes:** polar motion + nutation are **neglected** (enough for amateur tolerance).
- **Tolerance:** arcsecond.
- **Source:** Vallado eq. 3-83 (simplified).
- **Added:** F2. **Status:** active.

### Geodetic → ECEF (WGS84)

- **Purpose:** observer `(lat, lon, alt)` → ECEF.
- **Input:** lat (rad), lon (rad), alt (m).
- **Output:** r_ecef (m).
- **Formula:**
  ```
  N = a / sqrt(1 - e²·sin²(lat))                // prime vertical radius
  x = (N + alt) · cos(lat) · cos(lon)
  y = (N + alt) · cos(lat) · sin(lon)
  z = (N · (1 - e²) + alt) · sin(lat)
  ```
- **Constants:** WGS84 a, e² (§2).
- **Tolerance:** mm.
- **Source:** Vallado eq. 3-7.
- **Added:** F2. **Status:** active.

### ECEF → ENU → (azimuth, elevation, range)

- **Purpose:** topocentric az/el/range of the satellite relative to the observer, from the satellite's ECEF position.
- **Input:** r_sat_ecef, r_obs_ecef (km), observer (lat, lon) (rad).
- **Output:** azimuth (rad, 0..2π), elevation (rad, -π/2..π/2), range (km).
- **Formula:**
  ```
  Δ = r_sat_ecef - r_obs_ecef                   // km vector

  // ENU rotation matrix (geodetic up):
  up    = ( cos(lat)·cos(lon),  cos(lat)·sin(lon),  sin(lat))
  east  = (-sin(lon),            cos(lon),           0      )
  north = (-sin(lat)·cos(lon), -sin(lat)·sin(lon),  cos(lat))

  e = dot(Δ, east)
  n = dot(Δ, north)
  u = dot(Δ, up)

  range     = sqrt(e² + n² + u²)
  elevation = asin(u / range)
  azimuth   = atan2(e, n)         // 0=N, 90=E
  if azimuth < 0 then azimuth += 2π
  ```
- **Tolerance:** the F2 target is an az/el difference < 0.5°.
- **Note:** the "WGS84 geodetic vs geocentric" mistake, if made here, increases the deviation as latitude grows.
- **Source:** Vallado §4.4.
- **Added:** F2. **Status:** active.

---

## 5. F4 — Pass planner

### 5.1 Parameters

| Name | Default | Unit | Rationale |
|---|---|---|---|
| `coarse_step` | 30 | s | A LEO pass is usually ≥ 5 min; 30 s guarantees at least 10 samples per AOS-LOS interval; no sign-change miss risk. |
| `bisection_tolerance` | 1 | s | The target is "< 30 s difference vs Heavens-Above"; a 1 s internal tolerance is enough. |
| `bisection_max_iter` | 50 | — | log2(86400) ≈ 17; a safety margin. |
| `min_elevation_deg` | 0 | degree | Default is the true horizon; adjustable in the UI (5°–10° amateur practice). A terrain horizon profile is added in F8. |
| `min_elevation_clamp` | [0, 89] | degree | IPC boundary clamp on caller-supplied `min_elevation_deg` (`commands/passes.rs`; canonized 2026-07-12 audit): 90°+ would make every pass empty and negative masks are meaningless. |
| `polar_sample_step` | 5 | s | ~60–180 samples between AOS-LOS, a smooth SVG path. |
| `hours_ahead_default` | 24 | hour | The roadmap "24h ≥ 4 passes" target. |
| `hours_ahead_max` | 168 | hour | Input clamp for the single-satellite pass window (2026-07-04 audit item — `hours_ahead` was unbounded): the UI horizon field allows up to 7 days; anything larger is a client bug. |
| `schedule_hours_max` | 48 | hour | All-sky schedule window clamp (§5.9): the batch scans every TLE-backed satellite (~350), so its budget is tighter than the single-satellite command. |
| `schedule_min_max_el` | 10 | degree | §5.9 default max-elevation floor. Numerically equal to `marginal_threshold` (§5.6) by design: passes peaking below it are "poor" and, at ~350 satellites, flood the timeline (1500+ passes / 24 h). Semantically a UI filter default, not a classification band. |
| `pass_lookback_minutes` | 30 | min | `list_passes` sliding window (§5.2 note): scan starts this far before "now" so an in-progress pass keeps its real AOS; covers LEO/MEO pass durations. |
| `pass_duration_max_hours` | 24 | hour | Cap for caller-supplied AOS→LOS windows (`get_pass_track`, doppler curve, rotor brief/feasibility — 2026-07-04 audit follow-up): these commands sample the whole window and IPC arguments are untrusted. Longest real HEO passes run a few hours; a reversed window is rejected too (`los > aos`). |
| `feasibility_max_passes` | 200 | — | Upper bound on caller-supplied passes per `list_pass_feasibility` request; each pass costs a full track sampling, and a 7-day LEO window tops out around ~110 passes. |
| `score_duration_saturate` | 600 | s | No extra points above 10 min — fair to a short pass vs an overhead pass. |
| `score_norm_denominator` | 8100 | — | 90² = 8100 for max_el²; normalizes the score to [0, 1]. |
| `overhead_threshold` | 70 | degree | An "overhead pass" amateur convention. |
| `good_threshold` | 30 | degree | The amateur-radio "workable" lower bound. |
| `marginal_threshold` | 10 | degree | Below this is "poor" (e.g. low SNR, terrain blockage). |

### 5.2 Sign-change detection (coarse scan)

- **Purpose:** catch elevation sign changes to find pass candidates.
- **Input:** `(t_from, t_until, coarse_step, min_elevation_deg)`.
- **Output:** a list of `(aos_interval, los_interval)` pairs.
- **Formula:**
  ```
  for t = t_from .. t_until step coarse_step:
      e[t] = elevation(t) - min_elevation_deg
  for consecutive (t_i, t_{i+1}):
      if e[t_i] < 0 and e[t_{i+1}] ≥ 0:   AOS candidate (t_i, t_{i+1})
      if e[t_i] > 0 and e[t_{i+1}] ≤ 0:   LOS candidate (t_i, t_{i+1})
  ```
- **Edges:**
  - Elevation already ≥ min at the window start: a half pass; **discarded**.
  - AOS found but the matching LOS is outside the window: a half pass; **discarded**.
- **Sliding-window note (2026-07-09):** the half-pass rule made `list_passes` drop the pass a
  "visible now" satellite is currently in, so consumers (Quick Track timeline/trace, score badge)
  pointed at an unrelated future pass. `find_passes_overlapping_now` scans from
  `now − pass_lookback_minutes` and filters `los ≤ now`, so an in-progress pass is returned with its
  real (past) AOS. The core scan/bisection formulas are unchanged; a satellite above the horizon
  longer than the look-back (e.g. GEO) still has no AOS in the window and stays dropped.
- **Added:** F4. **Status:** active.

### 5.3 AOS/LOS bisection

- **Purpose:** a root within a sign-change interval at 1 s precision.
- **Input:** `(t_low, t_high, min_elevation_deg, tolerance, max_iter)`.
- **Output:** `t_root` such that `elevation(t_root) ≈ min_elevation_deg`.
- **Formula:**
  ```
  for i in 1..max_iter:
      t_mid = (t_low + t_high) / 2
      e_mid = elevation(t_mid) - min_elevation_deg
      if |t_high - t_low| < tolerance: return t_mid
      if sign(e_mid) == sign(elevation(t_low) - min_elevation_deg):
          t_low = t_mid
      else:
          t_high = t_mid
  return t_mid    // if tolerance not reached (should not happen)
  ```
- **Why bisection (not Newton):** near the horizon the elevation curve is not steep; Newton's large step can change sign (especially on low-max-el passes where the curve passes slowly). Bisection guarantees a 1 s tolerance.
- **Verification:** F4 manual — Heavens-Above 3-pass comparison, difference < 30 s.
- **Added:** F4. **Status:** active.

### 5.4 TCA parabolic fit

- **Purpose:** an analytic estimate of the max-elevation instant between AOS and LOS.
- **Input:** an `(t_-1, t_0, t_+1)` triple between AOS and LOS (from the coarse scan, near the max).
- **Output:** `(t_peak, e_peak)`.
- **Formula (3-point quadratic fit):**
  ```
  Δ = t_+1 - t_0     (= t_0 - t_-1)
  d_neg = e[t_-1]
  d_zero = e[t_0]
  d_pos = e[t_+1]
  denom = d_pos - 2·d_zero + d_neg
  if |denom| < 1e-9:   // degenerate parabola, fallback
      t_peak = t_0
  else:
      offset = 0.5 · Δ · (d_neg - d_pos) / denom
      t_peak = t_0 + offset
  e_peak = elevation(t_peak)    // with a single SGP4 propagate
  ```
- **Why a parabolic fit:**
  - Newton: extra gradient computation, overshoot risk.
  - 30 s step + parabolic fit: residual error typically < 0.1 s (the elevation curve is smooth on LEO passes).
- **Guard:** `denom ≈ 0` → fall back to the sample-max t_0.
- **Implementation note (2026-07-12 audit):** the code (`pass_planner.rs::parabolic_peak_time`)
  uses the **general 3-point quadratic Lagrange fit**, not the symmetric equal-spacing form above:
  the bracketing samples are clipped to AOS/LOS, so the spacing can be unequal near the pass
  edges. At equal spacing the two forms are algebraically identical. Extra guards beyond the
  formula: a concave-up parabola (`a ≥ 0`) and a peak outside the `[t_-1, t_+1]` bracket also
  fall back to the discrete sample max.
- **Added:** F4. **Status:** active.

### 5.5 Pass score

- **Purpose:** rank passes by quality.
- **Input:** `(max_elevation_deg, duration_sec)`.
- **Output:** `score ∈ [0, 1]`.
- **Formula:**
  ```
  duration_factor = min(duration_sec / score_duration_saturate, 1.0)
  score = (max_elevation_deg² / score_norm_denominator) · duration_factor
  ```
- **Behavior:**
  - 90° + 10 min = **1.000**
  - 60° + 8 min = 0.444 · 0.800 = **0.356**
  - 30° + 5 min = 0.111 · 0.500 = **0.056**
  - 10° + 2 min = 0.012 · 0.200 = **0.002**
- **Why squared:** a linear weight on max-el understates the 80° vs 60° difference; squaring gives a more intuitive ordering (Heavens-Above-like).
- **Added:** F4. **Status:** active.

### 5.6 Pass classification

- **Purpose:** UI color/label band.
- **Input:** `max_elevation_deg`.
- **Output:** `Overhead` | `Good` | `Marginal` | `Poor`.
- **Formula:**
  ```
  if max_el ≥ overhead_threshold:   Overhead
  elif max_el ≥ good_threshold:     Good
  elif max_el ≥ marginal_threshold: Marginal
  else:                             Poor
  ```
- **Added:** F4. **Status:** active.

### 5.7 Polar-plot projection

- **Purpose:** convert an `(az, el)` sample to polar-plot Cartesian coordinates.
- **Input:** `(azimuth_deg, elevation_deg)`, plot_radius (px).
- **Output:** `(x, y)` (plot center is the origin).
- **Convention:** **sky-view** (observer on their back, facing the sky). N at top, **E on the left**, S at bottom, **W on the right**. The difference from map-view (N top, E right) is that the east/west axis is mirrored.
- **Formula:**
  ```
  r_norm = (90 - elevation_deg) / 90        // zenith=0, horizon=1
  az_rad = azimuth_deg · π / 180
  x = -plot_radius · r_norm · sin(az_rad)   // sky-view: x axis mirrored from map-view
  y = -plot_radius · r_norm · cos(az_rad)   // y positive down (SVG), N at top
  ```
- **Sanity:** az=0 → (0, −r) N; az=90 → (−r, 0) **E left**; az=180 → (0, r) S; az=270 → (r, 0) **W right**.
- **Rationale:** Heavens-Above, GPredict, SatPC32, Orbitron, and planetarium software use sky-view. The amateur-radio workflow cross-checks with this software, so ecosystem alignment was chosen. Map-view (E right, compass convention) is **equally valid** but not the default in SkyComet.
- **Direction labels:** N (top), E (left), S (bottom), W (right). Elevation rings at 30° and 60° radii.
- **Runtime toggle (2026-07-07, B-001):** the Quick Track sky view exposes a per-view Sky/Map
  switch (`PolarPlot` `view` prop, persisted in localStorage). It flips only the x sign
  (`xSign = -1` sky, `+1` map) and swaps the E/W labels; the sky-view sign stays the canon default.
- **Added:** F4. **Status:** active (v2, switched to sky-view 2026-05-27). **Old:** v1 map-view (E right) — changed as a convention preference.

### 5.8 Atmospheric refraction

- **Status:** **neglected** (F4-F7).
- **Rationale:** the visible elevation at the horizon is really ~0.5° higher (Bennett 1982 formula), ~0.1° at 5°. Within the F2 tolerance (< 0.5°). Practically zero impact for amateur-radio operation.
- **Reconsideration:** in F8+ together with terrain horizon (the Bennett formula is added here if needed).

### 5.9 All-sky schedule (Pass Planner timeline)

- **Purpose:** every TLE-backed satellite's passes over `[now, now + H]` on one time scale — the Pass Planner hero view.
- **Input:** `(hours_ahead ≤ schedule_hours_max, min_elevation_deg, min_max_elevation_deg)`.
- **Output:** per-satellite pass lists; satellites sorted by their first AOS. In-progress passes are included with their real (past) AOS (§5.2 sliding-window note).
- **Method:** one `find_passes_overlapping_now` run per satellite — §5.2/§5.3/§5.4 formulas unchanged, no new math. Passes with `max_el < min_max_elevation_deg` are dropped and satellites left with no passes are omitted. Missing/unparseable TLEs are skipped best-effort (same policy as the "Visible now" batch, §12).
- **Cost:** ~350 satellites × (24 h / `coarse_step` 30 s) ≈ 10⁶ propagations per refresh → the `list_all_passes` command runs the batch on a blocking worker thread, on demand only (no periodic loop).
- **Added:** Pass Planner sprint (2026-07-09). **Status:** active.

---

## 6. F6 — RF / Doppler / link budget

### 6.1 Parameters (antenna + radio profile)

The input fields of all RF formulas. Storage: a single JSON row in the `profiles` table (Migration
0004). Default values are for the **first seed** (a G-5500 + 7-element UHF yagi assumption); the
operator overrides them via Settings → Profile.

| Field | Unit | Default (seed) | Rationale / source |
|---|---|---|---|
| `antenna_model` | string | "Generic 7el UHF Yagi" | UI label only. |
| `antenna_gain_dbi` | dBi | 12.0 | Typical boresight gain of a 7-element yagi (Balanis §10). |
| `antenna_hpbw_deg` | degree | 40 | 7-element yagi 3 dB beamwidth (HPBW); first-null beamwidth ~2.2× this. The F6 off-axis model uses only HPBW (§6.5). |
| `antenna_polarization` | enum | "LHCP" | Enum: `LHCP`, `RHCP`, `LinearH`, `LinearV`. ISS UHF voice is LHCP; most LEO amateur downlinks are circular. |
| `feed_loss_db` | dB | 1.5 | ~10 m LMR-400 @ 437 MHz + 2 connectors. |
| `tx_power_w` | W | 25.0 | Typical HT/mobile amateur output. Used in the uplink computation. |
| `rx_noise_figure_db` | dB | 3.0 | A modern UHF preamp NF; ~5–7 dB without a preamp. |
| `rx_bandwidth_hz` | Hz | 15000 | NBFM voice (15 kHz IF BW); APRS 1k2 ~6 kHz, SSB ~2.4 kHz — varies by mode. |

**Notes:**
- These fields are not mandatory, but without them the §6.6 link budget cannot be computed; the UI shows a "profile missing" warning.
- `antenna_hpbw_deg` and `antenna_gain_dbi` are kept independent (they are actually related: `G ≈ 41253 / (HPBW_az · HPBW_el)`, Kraus §11). The F6 seed treats both as independent; the operator enters both from a datasheet.
- The B-002 rotor-profile fields (slew rate, az_overlap, etc.) are defined in §8 (F8 work).

**Added:** F6. **Status:** active.

### 6.2 Doppler shift

- **Purpose:** the received-frequency shift due to the satellite's radial velocity.
- **Input:**
  - `f_tx` — the satellite's nominal transmit frequency (Hz).
  - `range_rate` — the observer-satellite **slant-range derivative** `d(range)/dt` (m/s). Source: a numerical derivative from two consecutive SGP4 steps, or analytically `dr/dt = dot(Δ_ecef, v_rel_ecef) / |Δ_ecef|`.
- **Output:**
  - `f_obs` — the frequency received by the observer (Hz).
  - `delta_f = f_obs − f_tx` (Hz, signed).
- **Formula (classical non-relativistic, sufficient for `v << c` — LEO max ~7.7 km/s ≪ c):**
  ```
  f_obs = f_tx · (1 − range_rate / c)
  delta_f = f_obs − f_tx = −f_tx · range_rate / c
  ```
- **Sign convention:**
  - `range_rate > 0` → satellite **receding** (slant range increasing) → `delta_f < 0` (frequency falls, "redshift").
  - `range_rate < 0` → satellite **approaching** → `delta_f > 0` (frequency rises, "blueshift").
- **Constants:**
  - `c = 299_792_458 m/s` (§2 "Light speed c").
- **Tolerance:** **±100 Hz** (roadmap §F6). In practice bounded by `range_rate` accuracy; for LEO a ~1 m/s SGP4 velocity error → `437e6 · 1 / 3e8 ≈ 1.5 Hz` contribution → easily within tolerance.
- **Source:** Vallado §11.7 "Tracking and Geolocation"; ARRL Antenna Book §17 doppler section.
- **Verification (sanity):**
  - ISS UHF voice @ 437.800 MHz, near AOS `range_rate ≈ +6.8 km/s` (receding, near horizon):
    - `delta_f = −437.800e6 · 6800 / 299_792_458 ≈ −9_930 Hz ≈ −9.93 kHz`
  - Near LOS a symmetric `+9.93 kHz`. Total AOS→LOS swing ≈ **±10 kHz**.
  - At TCA `range_rate ≈ 0` → `delta_f ≈ 0` (S-curve zero crossing).
- **Notes:**
  - Relativistic correction (the `γ` factor) is on the order of `v/c ≈ 2.3e-5`; the neglected error is ~0.2 Hz — well below tolerance.
  - "Pre-doppler" (uplink): applied in the opposite direction on the TX side. Implemented as the
    frontend helper `correctedUplinkHz` (`frontend/src/screens/quick-track/doppler.ts`, the
    documented TS mirror of this section); core has no uplink function (corrected 2026-07-12
    audit — this note previously pointed at a nonexistent `doppler::uplink_corrected_tx_hz`).
  - **Doppler curve sampling (IPC bounds, `commands/rf.rs`):** `DOPPLER_DEFAULT_SAMPLES = 121`
    (a 10-min pass at ~5 s spacing), clamp `DOPPLER_MIN_SAMPLES = 16`,
    `DOPPLER_MAX_SAMPLES = 1024` — caller-supplied `samples` is untrusted input.
- **Added:** F6. **Status:** active.

### 6.3 FSPL (free space path loss)

- **Purpose:** propagation loss in free space at distance `d` km, frequency `f` MHz.
- **Input:**
  - `d_km` — slant range (km). Source: the §4 ECEF→ENU→Range output.
  - `f_MHz` — carrier frequency (MHz).
- **Output:** `FSPL_dB` (dB, a **positive** loss — subtracted in the link budget).
- **Formula:**
  ```
  FSPL_dB = 20·log10(d_km) + 20·log10(f_MHz) + 32.44
  ```
- **Derivation of the `32.44` constant (for km + MHz units):**
  ```
  FSPL = (4π · d / λ)²        (linear power ratio)
       = (4π · d · f / c)²     (λ = c/f)
  10·log10(FSPL) = 20·log10(4π/c) + 20·log10(d) + 20·log10(f)

  For d [m] and f [Hz]: constant = 20·log10(4π / 299_792_458) ≈ −147.55 dB
  For d [km] and f [MHz]: add 20·log10(1000) + 20·log10(1e6) = 60 + 120 = +180 dB
  total constant = −147.55 + 180 = +32.45 dB
  Rounded to 32.44 (both values appear in the literature; we use 32.44 — consistent with ITU-R P.525).
  ```
- **Constants:**
  - `FSPL_K_DB_KM_MHZ = 32.44` (dB) — the derivation above. A named `const` in `core/analysis/loss_models.rs`.
  - `c = 299_792_458 m/s` (§2).
- **Tolerance:** **±0.1 dB** (closed-form; error sources are only float rounding + constant rounding).
- **Source:** ITU-R P.525-4 "Calculation of free-space attenuation"; Balanis "Antenna Theory" §2.17 (Friis eq.).
- **Verification (sanity — roadmap §F6 target):**
  - `f = 437 MHz`, `d = 800 km`:
    - `20·log10(800) = 58.0618 dB`
    - `20·log10(437) = 52.8083 dB`
    - Total: `58.0618 + 52.8083 + 32.44 = 143.3101 dB`
  - Result: **143.31 dB** ✓ (matches roadmap §F6).
  - Second sanity: `f = 145.990 MHz` (ISS VHF voice), `d = 800 km`:
    - `20·log10(145.990) = 43.2843`
    - Total: `58.0618 + 43.2843 + 32.44 = 133.79 dB`
- **Notes:**
  - Atmospheric absorption (oxygen + water vapor) is < 0.1 dB for the amateur UHF/VHF band; neglected.
  - Rain attenuation: < 0.05 dB/km for UHF/VHF — neglected.
- **Added:** F6. **Status:** active.

### 6.4 Polarization mismatch loss

- **Purpose:** the power loss when transmit and receive antenna polarizations differ.
- **Input:**
  - `pol_tx` — satellite polarization (enum: LHCP, RHCP, LinearH, LinearV).
  - `pol_rx` — operator antenna polarization (same enum).
  - For linear-vs-linear, an extra input: `delta_theta_deg` — the angle difference between the two linear antennas (degrees). If unknown, the F6 implementation takes a **worst-case average of 3 dB**.
- **Output:** `L_pol_dB` (dB, positive loss).
- **Formula (combination table):**
  ```
  // (1) Same kind and same orientation:
  Linear vs Linear, Δθ = 0°       →  L_pol_dB = 0
  Circular vs Circular, same hand →  L_pol_dB = 0  (LHCP↔LHCP or RHCP↔RHCP)

  // (2) Linear vs Linear, angle difference Δθ:
  L_pol_dB = −20·log10(|cos(Δθ)|)
    Δθ = 0°   → 0 dB
    Δθ = 45°  → 3.01 dB
    Δθ = 90°  → ∞ (in practice limited by receiver XPI, ~25 dB)

  // (3) Circular vs Circular, opposite hand (LHCP ↔ RHCP):
  L_pol_dB ≈ 20 dB
    (theoretically ∞; limited in practice by antenna axial ratio ~1-3 dB,
     giving a practical isolation band of ~20-25 dB. 20 dB is the conservative
     end of that band.)

  // (4) Circular vs Linear (either direction):
  L_pol_dB = 3.0 dB   (exact; a circular field splits equally into two orthogonal
                        linear components → a linear antenna captures half → 10·log10(2) = 3.01 dB)
  ```
- **Constants (names = `core/analysis/loss_models.rs`, aligned 2026-07-12 audit):**
  - `CIRC_TO_LINEAR_LOSS_DB = 3.0103` — derived `10·log10(2)`.
  - `PRACTICAL_CROSS_POL_LOSS_DB = 20.0` — practical cross-CP isolation (axial-ratio band above).
  - `ORTHOGONAL_LINEAR_CAP_DB = 25.0` — the `delta_theta = 90°` cap (receiver XPI bound,
    instead of numeric ∞). *The code carried 30.0 until the 2026-07-12 audit; 25.0 is the
    canon value and the code now matches.*
- **Tolerance:** **±0.5 dB** (including axial-ratio tolerance).
- **Source:** Balanis "Antenna Theory" §2.12; Stutzman & Thiele "Antenna Theory and Design" §4.
  (An earlier revision attributed the 20 dB figure to ITU-R BO.652; the attribution could not be
  verified against the primary document in the 2026-07-12 literature check and was dropped —
  the value itself is standard practice, e.g. ITU-R S-series XPI discussions use 20–25 dB.)
- **Verification (sanity — roadmap §F6):**
  - ISS UHF (LHCP) ↔ operator linear yagi → **3.0 dB** ✓.
  - LHCP ↔ LHCP → 0 dB ✓.
  - LinearH ↔ LinearV (`Δθ = 90°`) → 25 dB (gated).
  - LinearH ↔ Linear@45° → `−20·log10(cos 45°) = 3.01 dB`.
- **Notes:**
  - **Implemented subset (made explicit in the 2026-07-12 audit):** the polarization enum carries
    only `LHCP / RHCP / LinearH / LinearV`, so the implementation covers the table's discrete
    combinations (Δθ ∈ {0°, 90°} for linear-linear). The **arbitrary-Δθ formula (2)** and the
    "`delta_theta` unknown → 3 dB average + 'estimated' badge" behavior are **forward-spec**;
    they become implementable only when a Δθ input (or a satellite-attitude model) exists.
  - Faraday rotation (the ionosphere rotates linear polarization): noticeable at VHF (~30°–180°), ~10°–40° at UHF, negligible at L-band. Neglected in F6.
- **Added:** F6. **Status:** active (combination table); formula (2) arbitrary Δθ: forward-spec.

### 6.5 Off-axis antenna gain

- **Purpose:** the gain reduction at `θ` degrees off the antenna boresight.
- **Input:**
  - `G_max_dbi` — boresight gain (`antenna_gain_dbi`, §6.1).
  - `hpbw_deg` — 3 dB beamwidth (full width, `antenna_hpbw_deg`, §6.1).
  - `theta_off_deg` — **one-sided** offset angle from boresight (degrees). So `θ = 0` is boresight; `θ = HPBW/2` is the 3 dB point.
- **Output:** `G_theta_dbi` (dBi).
- **Formula (Gaussian beam approximation):**
  ```
  G(θ)_linear = G_max_linear · exp( −α · (θ / hpbw_deg)² )
  G(θ)_dB     = G_max_dB    − 10·log10(e) · α · (θ / hpbw_deg)²
              = G_max_dB    − 4.3429 · α · (θ / hpbw_deg)²

  Constant α (half-width convention):
    at θ = HPBW/2, G(θ)/G_max = 0.5 (−3 dB).
    ⇒ exp(−α · (1/2)²) = 0.5
    ⇒ α · 0.25 = ln(2) = 0.6931
    ⇒ α = 4·ln(2) ≈ 2.7726
  ```
- **`θ` convention:**
  - `θ` is the **one-sided** offset from boresight (0 ≤ θ).
  - `hpbw_deg` is the **full (two-sided) 3 dB beamwidth** (datasheet convention).
  - Verification: `θ = HPBW/2` → exponent `= −2.7726 · 0.25 = −0.6931` → `exp = 0.5` → exactly **−3 dB** ✓.
- **Constants:**
  - `GAUSSIAN_ALPHA = 2.7726` (= `4·ln(2)`). A named `const`; derivation above.
  - `LN10_OVER_10 = 0.2303` or equivalently `10·log10(e) = 4.3429` (dB ↔ Np conversion).
- **Tolerance:** **±1 dB** (Gaussian approximates the real pattern; not consistent with the first sidelobe). Valid for `θ ≤ ~1.5 · HPBW`.
- **Source:** Balanis "Antenna Theory" §15 (Yagi-Uda); Kraus "Antennas" §11.
- **Verification (sanity):**
  - `θ = 0` → `G(0) = G_max` (0 dB drop) ✓.
  - `θ = HPBW/2` → −3.0 dB ✓.
  - `θ = HPBW` → exponent `= −2.7726` → linear `= 0.0625` → −12.04 dB.
  - HPBW=40°, θ=10°: ratio `0.25`, exponent `−0.173`, dB drop `= 0.75 dB`.
- **Notes:**
  - The first sidelobe (typical yagi −13 dB) is not captured; the model gets **too pessimistic** as θ grows. UI "off-boresight" warning: θ > 1.5·HPBW.
- **Added:** F6. **Status:** active.

### 6.6 Link budget (downlink)

- **Purpose:** compute the received signal power and SNR margin at any instant of a pass.
- **Input:**
  - From the satellite: `tx_power_dbm_sat`, `tx_antenna_gain_dbi_sat` (often ~0 dBi omni — a constant for ISS in F6).
  - From geometry (§6.3, §6.4, §6.5): `L_fspl_db`, `L_pol_db`, `theta_off_deg` for off-axis.
  - From the operator profile (§6.1): `antenna_gain_dbi`, `antenna_hpbw_deg`, `feed_loss_db`, `rx_noise_figure_db`, `rx_bandwidth_hz`.
- **Output:**
  - `P_rx_dBm` — received signal power (dBm).
  - `N_dBm` — noise floor (dBm).
  - `SNR_dB = P_rx_dBm − N_dBm`.
  - `margin_dB = SNR_dB − required_snr_dB(mode)`.
- **Formula:**
  ```
  // 1. Received signal:
  G_rx(θ)_dBi = antenna_gain_dbi − 4.3429 · 2.7726 · (theta_off_deg / antenna_hpbw_deg)²
              (§6.5 Gaussian off-axis)

  P_rx_dBm = tx_power_dbm_sat
           + tx_antenna_gain_dbi_sat
           − L_fspl_db                 (§6.3)
           − L_pol_db                  (§6.4)
           − feed_loss_db_sat          (satellite feed; 0 if unknown)
           − feed_loss_db              (operator profile §6.1)
           + G_rx(θ)_dBi               (off-axis gain)

  // 2. Noise floor (kT_0 · B · NF):
  N_dBm = −174 + 10·log10(rx_bandwidth_hz) + rx_noise_figure_db

  // 3. SNR and margin:
  SNR_dB    = P_rx_dBm − N_dBm
  margin_dB = SNR_dB − required_snr_db(mode)

  // required_snr_db(mode): see the mode table below.
  ```
- **Required SNR by mode (single source: `core/analysis/link_budget.rs::required_snr_for_mode`,
  consolidated 2026-07-12 audit — the table previously lived duplicated in `commands/rf.rs` and
  `commands/rotor.rs`, with AFSK1k2 wrongly at 10 dB):**

  | Mode token (case-insensitive) | Required SNR | Constant | Rationale |
  |---|---|---|---|
  | `FM`, `FSK`, `GMSK` | 10 dB | `REQUIRED_SNR_FM_DB` | amateur FM-voice readability (ARRL); FSK/GMSK treated FM-equivalent until measured |
  | `AFSK1K2` | 8 dB | `REQUIRED_SNR_AFSK1K2_DB` | 1200 Bd AFSK packet decode threshold |
  | `SSB`, `USB`, `LSB` | 6 dB | `REQUIRED_SNR_SSB_DB` | SSB voice readability |
  | `CW` | 3 dB | `REQUIRED_SNR_CW_DB` | narrow-band by-ear copy |
  | anything else | 10 dB | `DEFAULT_REQUIRED_SNR_DB` | FM-equivalent fail-safe |

- **Satellite TX defaults (used when the frequency record carries no TX data; IPC callers can
  override; canonized 2026-07-12 audit):**
  - `DEFAULT_SAT_TX_POWER_W = 1.0` — typical amateur/CubeSat downlink is sub-watt to ~1 W
    (the §6.6 sanity case below deliberately uses ISS's stronger 5 W).
  - `DEFAULT_SAT_TX_GAIN_DBI = 0.0` — omni assumption.
  - Satellite polarization when unknown: **LHCP assumed** (most LEO amateur downlinks are
    circular; combined with a linear operator antenna this contributes the 3.01 dB of §6.4).
- **Constants:**
  - `THERMAL_NOISE_DBM_HZ = −174` (= `10·log10(k_B · T_0 · 1 Hz / 1 mW)`, `T_0 = 290 K`).
- **Tolerance:** **±2 dB** (cumulative — FSPL ±0.1, pol ±0.5, off-axis ±1, profile uncertainty ±1).
- **Source:** ARRL Antenna Book §17 "Link Budgets"; Maral & Bousquet "Satellite Communications Systems" §5.
- **Verification (sanity — ISS UHF voice nominal pass):**
  - Parameters: `f = 437.800 MHz`, `d = 800 km` (mid TCA), satellite `P_tx = 5 W = 37 dBm`, `G_tx_sat = 0 dBi`, feed_sat = 0, operator `G_rx = 12 dBi`, `HPBW = 40°`, `θ_off = 0°`, `feed_loss = 1.5 dB`, `BW = 15 kHz`, `NF = 3 dB`, pol LHCP↔Linear = 3 dB.
  - `L_FSPL = 143.31 dB` (§6.3).
  - `G_rx(0) = 12.0 dBi`.
  - `P_rx = 37 + 0 − 143.31 − 3.0 − 0 − 1.5 + 12.0 = −98.81 dBm`.
  - `N = −174 + 10·log10(15000) + 3 = −174 + 41.76 + 3 = −129.24 dBm`.
  - `SNR = −98.81 − (−129.24) = 30.43 dB`.
  - `margin = 30.43 − 10 = +20.43 dB`. ✓ (ISS UHF voice works — known field result).
- **Notes:**
  - The uplink budget has a separate symmetric `link_budget::uplink()` function. The first F6 iteration covers downlink only.
  - Atmospheric loss + rain + ionosphere are deferred to F7.
- **UI margin color convention:** margin ≥ 6 dB green, 0 ≤ m < 6 yellow, m < 0 red (ham link-design practice; code: `MARGIN_OK_DB = 6` in `core/analysis/link_budget.rs` + `viz/LinkBudgetTable.tsx`).
- **Added:** F6. **Status:** active (F6 close 2026-05-28).

### 6.7 Off-axis integration into the pass score (forward-spec)

- **Purpose:** the §5.5 pass score is enriched, when an antenna profile exists, by a "time spent within boresight" weight; passes with a narrow beamwidth or poor tracking score lower.
- **Proposed formula:**
  ```
  score_geom = (max_el_deg² / 8100) · min(duration_sec / 600, 1.0)    // §5.5 current

  // At each sample over the pass (polar_sample_step §5.1):
  for each sample (t, az, el):
      theta_off = angular_distance(antenna_pointing(t), satellite_direction(t))
      gain_factor_sample = 10^( G_rx(theta_off)_dBi / 10 ) / 10^( G_max_dBi / 10 )
                         = exp( −2.7726 · (theta_off / hpbw_deg)² )    // §6.5 linear

  gain_weight = mean(gain_factor_sample over pass)    // [0, 1]

  score_rf = score_geom · gain_weight
  ```
- **Tolerance / constant:** subject to the §5.5 and §6.5 tolerances; no independent constant.
- **Notes:**
  - "`antenna_pointing(t)`" with automatic rotor tracking = `satellite_direction(t)` → `theta_off ≈ 0`. Meaningful for a manual fixed azimuth.
  - The implementation does **not replace** §5.5; it is a separate `score_rf` field; the UI shows both scores.
- **Added:** F6. **Status:** planned (forward-spec).

---

## 7. F5 — Ground track / map projection

### 7.1 Parameters

| Name | Default | Unit | Rationale |
|---|---|---|---|
| `ground_track_window_minutes` | ±50 | minute | LEO orbital period ~90 min; ±50 min shows a full orbit + buffer around the selected satellite's current position. |
| `ground_track_step_sec` | 30 | s | ~200 points/orbit; a smooth SVG polyline, cheap to compute. |
| `dateline_split_threshold_deg` | 180 | degree | If the lon difference between two consecutive samples exceeds this, the polyline breaks at that point. |
| `map_width_px` | 720 | px | Equirectangular 2:1 ratio (720×360); fits under a 1500-row catalog. |
| `map_height_px` | 360 | px | Half of 720, preserving the projection. |
| `search_max_results` | 200 | rows | The UI table shows it comfortably without virtualization; the first 200 are shown even if more match. |
| `search_min_query_chars` | 1 | character | Even a single character triggers filtering; practical. |
| `catalog_stale_days` | 30 | day | Frequency + status is stable on the order of weeks; a 30-day "soft" stale threshold for a UI prompt. |
| `catalog_min_satellite_records` | 1000 | rows | SatNOGS full dump is ~2700 satellites; fewer than this is rejected as truncated/schema-broken. |
| `catalog_min_frequency_records` | 1000 | rows | SatNOGS full dump is ~4900 transmitters; conservative hard completeness floor. |
| `catalog_min_relative_percent` | 80 | percent | A full dump more than 20% below the stored baseline is rejected and cannot advance the 30-day freshness stamp. |
| `tle_sync_max_age_hours` | 2 | hour | CelesTrak GP data is checked on the provider's two-hour publication cadence. An immediate startup check and a 15-minute in-process timer call the sync coordinator; a request occurs only when both the last attempt and last success are at least 2 h old. This is a hard provider guard, including manual Catalog sync. |
| `tle_display_stale_hours` | 24 | hour | The health bar warns from the element's own epoch age, independently of the global fetch stamp. A successful provider request can legitimately return an element older than the request. |

All four managed groups are fetched and validated before storage changes. Empty/HTML/zero-valid or
partially rejected responses fail closed; successful batches are applied in one transaction in
canonical order `stations, weather, visual, amateur`. Rows absent from a response are deliberately
preserved because legacy TLE text has no trustworthy completeness marker. A newer stored epoch is
never overwritten by an older one (timestamps compare via SQLite `julianday`, not RFC3339 text),
and the `sync_tle_last_at` stamp advances only after commit. The caller then invalidates propagator
and pass-schedule caches.

### 7.2 Sub-satellite point (ECEF → geodetic lat/lon)

- **Purpose:** find the `(lat, lon, alt)` of the surface track point from the TEME position.
- **Input:** `r_teme` (km, F2 §4 SGP4 output), `t` (UTC).
- **Output:** `lat` (rad, -π/2..π/2), `lon` (rad, -π..π), `alt` (m, above the ellipsoid surface).
- **Formula:**
  ```
  // 1. TEME → ECEF (F2 §4 GMST rotation)
  gmst = gmst_radians(jd_utc(t))
  r_ecef.x =  cos(gmst)·r_teme.x + sin(gmst)·r_teme.y
  r_ecef.y = -sin(gmst)·r_teme.x + cos(gmst)·r_teme.y
  r_ecef.z =  r_teme.z

  // 2. ECEF → Geodetic (closed-form Bowring 1976, a single iteration is enough)
  p = sqrt(r_ecef.x² + r_ecef.y²)
  lon = atan2(r_ecef.y, r_ecef.x)

  // Bowring closed solution:
  b  = a · sqrt(1 - e²)              // semi-minor axis
  ep² = (a² - b²) / b²                // secondary eccentricity²
  θ  = atan2(r_ecef.z · a, p · b)
  lat = atan2(
    r_ecef.z + ep² · b · sin³(θ),
    p          - e²  · a · cos³(θ)
  )
  N   = a / sqrt(1 - e²·sin²(lat))
  alt = p / cos(lat) - N
  ```
- **Constants:** WGS84 `a`, `b`, `e²` (§2).
- **Tolerance:** mm level (closed form, equivalent to the iterative solution at LEO altitude).
- **Source:** Bowring, B.R. (1976). "Transformation from spatial to geographical coordinates." Survey Review 23 (181): 323–327.
- **Notes:**
  - At the poles (`p ≈ 0`) the `atan2` calls are numerically safe, but the **altitude** form
    `alt = p / cos(lat) − N` degenerates as `cos(lat) → 0`. The implementation
    (`coordinates.rs::ecef_to_geodetic`) falls back to `alt = |z| − b` when
    `|cos(lat)| ≤ 1e-9` — exact at the pole since `N·(1−e²) = b` there. (Note corrected in the
    2026-07-12 audit; it previously claimed no special case was needed.)
  - ISS sanity: `r_teme ≈ 6800 km` → `alt ≈ 420 km`, `lat ∈ ±51.6°` (orbital inclination).
- **Added:** F5. **Status:** active.

### 7.3 Dateline crossing split

- **Purpose:** keep the ground-track polyline from drawing a "horizontal line across the screen" at the ±180° lon seam.
- **Input:** a sample sequence `samples = [(t, lat_deg, lon_deg), ...]`.
- **Output:** broken polyline segments `segments = [[sample, ...], [sample, ...], ...]`.
- **Formula:**
  ```
  segments = [[samples[0]]]
  for i in 1 .. samples.len():
      Δlon = samples[i].lon_deg - samples[i-1].lon_deg
      if |Δlon| > dateline_split_threshold_deg:
          // Date line crossed; close the current segment, open a new one.
          segments.push([samples[i]])
      else:
          segments.last_mut().push(samples[i])
  ```
- **Edges:**
  - A polar orbit (high inclination) crosses the dateline typically 1–2 times per orbit; the algorithm is stateless.
  - Threshold 180°: with a practical 30 s step the lon change is normally < 5°; only the dateline crossing approaches the threshold.
  - A geosynchronous satellite (lon ~ constant) → a single segment, no split.
- **Added:** F5. **Status:** active.

### 7.4 Equirectangular (Plate Carrée) projection

- **Purpose:** `(lat_deg, lon_deg)` → screen `(x_px, y_px)`.
- **Input:** `lat_deg` (-90..90), `lon_deg` (-180..180), `width_px`, `height_px`.
- **Output:** `(x_px, y_px)`, origin top-left (SVG convention).
- **Formula:**
  ```
  x_px = (lon_deg + 180) / 360 · width_px
  y_px = (90 - lat_deg) / 180 · height_px
  ```
- **Sanity:**
  - `(0, 0)` (Gulf of Guinea) → `(width/2, height/2)` (screen center).
  - `(90, 0)` (north pole) → `(width/2, 0)` (top edge).
  - `(0, 180)` (dateline) → `(width, height/2)` (right edge).
  - `(0, -180)` (the other side of the dateline) → `(0, height/2)` (left edge).
- **Notes:**
  - Equirectangular over Mercator: the poles are not distorted, raw computation. Both an equatorial LEO and a polar orbit are readable.
  - The projection map is a `naturalearthdata` `ne_110m_admin_0_countries` SVG (public-domain attribution) → embedded, no runtime fetch.
- **Tolerance:** projection is lossless; zoom is considered after F8.
- **Added:** F5. **Status:** active.

### 7.5 Frequency-satellite mapping

- **Purpose:** fetch all active transmitters for a NORAD ID from the `satellite_frequencies` table.
- **Input:** `norad_id` (u32).
- **Output:** `Vec<FrequencyRecord>` (order: `status='active'` first, then ascending `downlink_low_hz`).
- **SQL:**
  ```sql
  SELECT uplink_low_hz, uplink_high_hz, downlink_low_hz, downlink_high_hz, mode, description, status
    FROM satellite_frequencies
   WHERE norad_id = ?1
   ORDER BY (status = 'active') DESC, downlink_low_hz ASC;
  ```
- **Notes:**
  - A single satellite can have 10+ transmitters in SatNOGS (e.g. ISS Voice / Packet / SSTV); the UI shows all, the F6 link budget picks the active one.
  - `mode` is a string, not an enum (SatNOGS varies: "FM", "FM Voice", "AFSK1k2", …); parsed + normalized in F6.
- **Added:** F5. **Status:** active.

### 7.6 Catalog search

- **Purpose:** filter the `satellites` table by the user's query.
- **Input:** `query` (string, trimmed), `limit` (default 200), `amateur_only` (bool, default `true`).
- **Output:** `Vec<SatelliteSummary>` (norad_id, name, status, has_tle, has_frequency).
- **SQL:**
  ```sql
  SELECT s.norad_id, s.name, s.status,
         (t.norad_id IS NOT NULL) AS has_tle,
         (EXISTS(SELECT 1 FROM satellite_frequencies f WHERE f.norad_id = s.norad_id AND f.status='active')) AS has_frequency
    FROM satellites s
    LEFT JOIN satellites_tle t ON t.norad_id = s.norad_id
   WHERE (s.name LIKE '%' || ?1 || '%' COLLATE NOCASE
      OR CAST(s.norad_id AS TEXT) = ?1)
     AND (?3 = 0 OR t.source = ?4)
   ORDER BY (s.status = 'alive') DESC, s.name COLLATE NOCASE
   LIMIT ?2;
  ```
- **Performance target:** 1500–1700 rows × LIKE + LEFT JOIN — < 20 ms in SQLite; combined with a 200 ms UI debounce the user feels a "< 100 ms response".
- **Notes:**
  - FTS5 rejected: no gain at 1700 rows, and it would add migration/sync complexity.
  - `has_tle` and `has_frequency` are used for the "No TLE" / "No Frequency" badges in the UI.
- **Default scope — amateur-radio-only (2026-07-11):** `satellites` (SatNOGS DB full dump, ~2700
  rows, every lifecycle status) and `satellites_tle` (CelesTrak, 4 groups, ~350 rows, currently-orbiting
  only) cover very different populations. Measured on the 2026-07-11 seed: only 146/2766 satellites
  (5.3%) had any TLE, and 1014/2766 (36.7%) were `status = 're-entered'` — with no default filter the
  Catalog screen was mostly "No TLE" badges plus dead hardware. `amateur_only=true`
  (`tle::fetcher::DEFAULT_AMATEUR_ONLY`, the SkyComet first-version default; Catalog's UI toggle is
  "Amateur radio" / "All satellites") restricts rows to `t.source = 'celestrak/amateur'`
  (`tle::fetcher::CelestrakGroup::Amateur.as_source()`), which reuses the group tag `sync::Dataset::Tle`
  already writes — no new fetch, no schema change. The same default (and the same `source` filter, via
  `tle::repo::list_summaries`) applies to every other satellite-picking surface: `list_satellites`
  (Quick Track / RF Planner / Satellite Passes "Amateur radio" tab), `list_visible_satellites`
  ("Visible now" tab), and `sky_schedule`/`list_all_passes` (Pass Planner's timeline).
  - **Multi-group satellites (fixed 2026-07-11):** `satellites_tle` keeps one row per NORAD, so a
    satellite that is a member of more than one CelesTrak group only keeps the `source` of whichever
    group `CelestrakGroup::ALL` synced *last* (§7.1). Oğuz caught this in practice — ISS (also
    `stations`/`visual`) was missing from every amateur-only view. Fix: `CelestrakGroup::ALL` now
    ends with `Amateur`, so an amateur-group satellite's tag always wins regardless of its other
    memberships; `scripts/build_catalog_snapshot.py` mirrors the same order and last-wins dedup for
    the bundled seed. **Invariant now compile-time guarded (2026-07-12):** a `const` assertion in
    `tle::fetcher` fails the build if `CelestrakGroup::ALL` does not end with `Amateur`, so appending
    a group after `Amateur` can no longer break the amateur-only filter silently (the runtime
    `amateur_group_is_synced_last` test is kept as complementary documentation). This hardens the
    single-`source` model but does not make multi-group membership first-class; the structural fix
    (a satellite↔group many-to-many table) is **B-017**, deferred to beta — see
    [ADR 0015](decisions/0015-tle-group-membership.md).
- **Added:** F5. **Status:** active. **Amateur-only default:** 2026-07-11, sprint mode.

### 7.7 Satellite footprint (horizon circle)

- **Purpose:** the ground circle within which the satellite is above the local horizon — a
  context overlay on the ground map (Quick Track).
- **Input:** sub-point `(lat, lon)` (deg), altitude `h` (km), point count `n`.
- **Output:** `n` `(lat, lon)` points around the ring (deg).
- **Formula:**
  ```
  λ = acos(R⊕ / (R⊕ + h))                        # Earth-central angular radius
  for θ in [0, 2π):
    lat = asin(sin(lat0)·cos(λ) + cos(lat0)·sin(λ)·cos(θ))
    lon = lon0 + atan2(sin(θ)·sin(λ)·cos(lat0), cos(λ) − sin(lat0)·sin(lat))
  ```
- **Constants/Parameters:** `R⊕ = 6378.137` km (§2, spherical); `FOOTPRINT_POINTS_DEFAULT = 72`.
- **Notes:** `λ` is the same `R⊕/(R⊕+h)` relation as the §11.1 horizon dip, here as a great-circle
  angular radius; the ring is the spherical destination-point locus at distance `λ`. Longitudes are
  wrapped to (−180, 180].
- **Verification:** unit tests in `core/orbit/ground_track.rs` — λ(800 km) ≈ 27.3°, θ=0 point due
  north at that distance, zero-altitude ring collapses to the sub-point, longitudes stay in range.
- **Added:** Sprint 2026-07 (Quick Track M3). **Status:** active.

---

## 8. F8 — Generic rotor: kinematics, feasibility, path & brief

> Decision: [ADR 0010](decisions/0010-generic-rotor-architecture.md). All formulas are **parametric** —
> variables come from the `RotorProfile`, with no bare G-5500 constant in code. The G-5500 is only a
> preset. Axis type `AxisType` ∈ `AzEl` | `AzOnly` | `ElOnly`; elevation-dependent formulas are skipped
> on an `AzOnly` profile, azimuth-dependent ones on an `ElOnly` profile.

### 8.1 Parameters (from RotorProfile)

| Symbol | Source | Unit | Description |
|---|---|---|---|
| `range_min`, `range_max` | profile (per axis) | degree | Rotor physical range. May satisfy `range_max − range_min > 360` for overlap (e.g. az 0→450). |
| `slew_rate` | profile (per axis) | °/s | Maximum angular rate. |
| `resolution` | profile (per axis) | degree | Command/read quantization step. |
| `deadband` | profile (per axis) | degree | The rotor does not move for an error below this threshold. |
| `park` | profile (per axis) | degree | Park (rest) position, within `range`. |
| `flip.enabled`, `flip.threshold_deg` | profile (AzEl only) | – / degree | Overhead flip mode and its trigger elevation. |
| `az(t)`, `el(t)` | pass track (§5) | degree | Topocentric pointing; the sampled pass. |

Named canon constants (forward-spec):

| Constant | Default | Description |
|---|---|---|
| `ROTOR_SLOW_RATIO` | 2.0 | Feasibility "slow"↔"impossible" boundary (required/slew ratio). |
| `PREPOSITION_SAFETY_S` | 3.0 s | Pre-position safety margin. |
| `BRIEF_GATE_CAP` | 39 | Brief-score cap when a gate fires (guarantees <40). |
| Brief weights | `W_EL=0.25`, `W_MARGIN=0.30`, `W_WX=0.20`, `W_ROTOR=0.15`, `W_OFFAXIS=0.10` | Σ = 1.0 (§8.7). |
| `EL_REF_DEG` | 60 | Elevation quality saturation. |
| `OFFAXIS_REF_DB` | 6.0 dB | Off-axis loss quality normalization. |

### 8.2 Position quantization, deadband & protocol scale

- **Quantization:** `pos_q = round(pos / resolution) · resolution`. Commands and reads round to this step.
- **Deadband gate:** for target `t` and current `c`, the rotor moves only if `|wrap(t − c)| ≥ deadband`; otherwise it stays put (avoiding needless micro-motion).
- **Protocol scale (`ProtocolSpec`):** decode `value = raw · scale + offset`; encode `raw = (value − offset) / scale`. For GS-232, `scale = 1`, `offset = 0` (whole degrees). **Quantization happens at the protocol's numeric precision** — that precision is the token format spec's precision (e.g. `%03.0f` → 1° whole degrees, `%.1f` → 0.1°), **not** a fixed round to whole degrees (otherwise decimal-degree protocols lose the fraction). This is the only protocol-numeric part of §8; the template/parse structure belongs to the data model (ADR 0010 K3).

### 8.3 Peak angular rate & feasibility

Axis angular rates by finite difference from the pass samples:

```
ω_az(t) = |wrap(az(t+Δt) − az(t))| / Δt        # wrap → (−180, 180]
ω_el(t) = |el(t+Δt) − el(t)| / Δt
peak_az = max_t ω_az(t),   peak_el = max_t ω_el(t)
```

> Azimuth rate spikes near zenith: as `el → 90°`, `ω_az → ∞`. This is the physical reason overhead
> passes are "impossible"; flip mode (§8.5) mitigates it.

Per-axis ratio `r_axis = peak_axis / slew_rate_axis`. Classification (the worst axis decides the pass):

```
r ≤ 1                      → "ok"        (rotor tracks without error)
1 < r ≤ ROTOR_SLOW_RATIO   → "slow"      (rotor lags, tracks with limited error)
r > ROTOR_SLOW_RATIO       → "impossible"(the zenith sweep cannot be caught)
```

On an `AzOnly` profile only `r_az` is evaluated, on `ElOnly` only `r_el`. This class feeds the Pass
Planner "Rotor" column (`✓ / slow / impossible`) and the brief feasibility quality (§8.7).

### 8.4 Az-wrap shortest path (overlap-aware)

For a target sky azimuth `A` (∈ [0,360)) from the park az, generate all physical representations in
the rotor range and pick the one nearest park:

```
C = { A + 360k : k ∈ ℤ,  range_min ≤ A + 360k ≤ range_max }
pos*   = argmin_{c ∈ C} |c − park_az|
path_az = |pos* − park_az|              # degrees
```

The overlap zone (`range_max − range_min > 360`) is used automatically via this set — no separate
CW/CCW branching. Without overlap (`range = [0,360)`), `C` has one element and the result is the
standard shortest arc. Since the elevation axis is monotonic, `path_el = |el_target − park_el|`.

### 8.5 Flip decision (AzEl + `flip.enabled` only)

An overhead pass (`max_el ≥ flip.threshold_deg`) can be tracked two ways:

- **Normal:** azimuth sweeps ~180° quickly around zenith (high `ω_az`, may exceed slew).
- **Flip:** the el axis goes past 90° to `el' = 180 − el`, az is shifted by `± 180` and held → the zenith az sweep disappears.

Decision:

```
use flip  ⇔  max_el ≥ flip.threshold_deg
          ∧  peak_az_rate(normal) > slew_az
          ∧  peak_az_rate(flip)   ≤ slew_az
          ∧  the flip maneuver fits in the remaining pass time
```

Otherwise stay in normal mode and apply the §8.4 az-unwrap. Flip is not evaluated on
`AzOnly`/`ElOnly` or with `flip.enabled = false`.

**Simplified implementation model (explicit — forward-spec, physical verification in F9):**
The canon does not give the full math of the flip *track* (the el'/az shift time series); therefore
`flip_recommended` uses this explicit model (`core/rotor/feasibility.rs`):
- Conditions 1 and 2 directly: `max_el ≥ threshold` ∧ `peak_az(normal) > slew_az`.
- **Condition 3 automatic:** in flip mode the az axis is held during the zenith crossing →
  `peak_az(flip) ≈ 0 ≤ slew_az` always holds (this is the point of flip).
- **Condition 4 (maneuver fits in time):** in flip the el axis travels `min_el → (180 − min_el)`,
  i.e. `(180 − 2·min_el)` degrees; this must fit in `duration_sec` at `slew_el`:
  `(180 − 2·min_el) / slew_el ≤ duration_sec`.
Full flip-track simulation (the real el'/az time series + tracking error) is left to the F9 physical
layer; F8.4 produces only a **recommendation decision** (boolean).

### 8.6 Pre-position time

From park to the AOS position the axes move simultaneously; the required time is that of the slowest axis:

```
t_axis        = path_axis / slew_rate_axis
t_preposition = max(t_az, t_el) + PREPOSITION_SAFETY_S
```

On an `AzOnly`/`ElOnly` profile only the present axis counts. The brief produces a "send the rotor on
its way" warning `t_preposition` seconds before AOS.

### 8.7 Operator brief score (0–100)

A weighted composite; each quality `q ∈ [0,1]`:

```
q_el      = min(max_el / EL_REF_DEG, 1)
q_margin  = clamp((margin_db − 0) / (MARGIN_OK_DB − 0), 0, 1)      # §6, MARGIN_OK_DB = 6
q_wx      = {G0:1.0, G1:0.8, G2:0.6, G3:0.3, G4:0.0, G5:0.0, unknown:0.5}   # §9 risk; stale → unknown
q_rotor   = {ok:1.0, slow:0.5, impossible:0.0}                     # §8.3
q_offaxis = clamp(1 − offaxis_loss_db / OFFAXIS_REF_DB, 0, 1)      # §6.5

score = 100 · (W_EL·q_el + W_MARGIN·q_margin + W_WX·q_wx + W_ROTOR·q_rotor + W_OFFAXIS·q_offaxis)
```

Gates (fail-safe):

```
TLE expired            → score = 0    (target null, fail_safe)
q_rotor = impossible   → score = min(score, BRIEF_GATE_CAP)
space weather ≥ G4     → score = min(score, BRIEF_GATE_CAP)
```

**TLE-expired threshold (defined 2026-07-12 audit — the gate previously had no numeric
definition and `get_operator_brief` hardcoded `tle_expired: false`, so it never fired):**

```
TLE_EXPIRED_HOURS = 168        # 7 days; core/rotor/feasibility.rs
tle_expired = (now − tle_epoch) > TLE_EXPIRED_HOURS
```

Rationale — the freshness ladder: 2 h provider-aligned auto-sync (§7.1
`tle_sync_max_age_hours`) keeps the local set current; an individual element epoch older than 24 h
gets a soft UI warning (SystemHealthBar); at 168 h SGP4 along-track drift
(1–3 km/day, §4) reaches 7–20+ km and pass timing/pointing for an operator brief is no longer
trustworthy → hard fail-safe. Wired in `get_operator_brief` from the TLE epoch; the DTO exposes
`tle_expired` so the UI can explain a zero score.

This satisfies the roadmap §F8 acceptance criteria: high elevation + good margin + calm weather +
rotor ok → ~96 (>70); expired/impossible/high-risk → ≤39 (<40).

### 8.8 Sanity (implemented in F8.4 — measured values)

- **Feasibility (`az_slew = 6°/s`, ROTOR_SLOW_RATIO = 2):** `peak_az = 6` → `r = 1.0` → **ok**;
  `peak_az = 9` → `r = 1.5` → **slow**; `peak_az = 60` (zenith sweep) → `r = 10` → **impossible**.
- Az-wrap (park = 0, target A = 350) — the overlap **direction** is decisive:
  - `range = [0, 360)` (no overlap): single candidate `{350}` → `path_az = 350`.
  - `range = [0, 450)` (high-side overlap): candidates `{350}` (710 out of range) → `path_az = 350`.
  - `range = [−10, 360)` (low-side overlap): candidates `{350, −10}` → `pos* = −10`, `path_az = 10`.
- **`t_preposition`:** path_az = 90, az_slew = 6°/s, safety 3 → `90/6 + 3 = 18 s`.
- **Brief (measured):** max_el 60 (=EL_REF) / margin +9 (≥MARGIN_OK_DB) / G0 / rotor ok /
  off-axis 0 → all qualities `q = 1` → **score = 100**. The same pass with **G4** → `q_wx = 0` →
  raw 80 → G4 gate `min(80, 39)` = **39** (< 40 ✓). The `impossible` rotor gate and `tle_expired → 0`
  are also verified by tests.

**Status:** implemented in F8.4 — feasibility/peak-rate (§8.3), flip decision (§8.5 simplified model),
pre-position (§8.6), brief score (§8.7) verified as pure functions + unit tests under `core/rotor/`.
Az-wrap (§8.4) in F8.3.

### 8.9 F9 — serial transport constants (SerialRotor)

> F9 adds only **transport + watchdog**; the protocol codec (`ProtocolEngine`, §8.2) comes from F8 and
> does not change. The constants below belong to the transport layer (`core/rotor/serial.rs`), defined
> as named `const`.

| Symbol | Default | Unit | Note |
|---|---|---|---|
| `READ_TIMEOUT_MS` | 500 | ms | Upper bound for a position-query response (GS-232 ~500 ms). The port read timeout is set to this. |
| `MAX_RETRY` | 3 | — | Retry count if the write→read→parse chain fails. |
| `RETRY_BACKOFF_MS` | 200 | ms | Wait between attempts. |
| `WATCHDOG_TIMEOUT_SEC` | 5 | s | If this long has passed since the last **successful** query, the connection is "lost" → `is_alive=false` (fail_safe; the UI warns and sends no motion). |

**Baud canon:** the G-5500 factory default is 1200 bps; the SkyComet canon is **9600 8N1** (assuming
the DIP switch is set; roadmap §F9 + GS-232B preset `TransportHints`). Baud is a **profile datum**
(`TransportHints.baud`), not a constant in code — the operator may use another rotor/baud.

**Limit validation (transport):** before sending a command, az/el is checked against the
`AxisProfile.range_min/max_deg` (§8.1) range; out of range → `OutOfRange` (no motion is sent). G-5500:
az 0–450°, el 0–180°. This is separate from §8.3 feasibility — feasibility scores the *trackability*
of a pass; this limit guards the physical validity of a single target command.

**Status:** implemented in F9 (2026-06-16) — `RotorBackend` trait + `SerialRotor` (`serialport` crate)
transport, mock-transport unit tests. Physical G-5500 verification (a real port + pass tracking) is pending.

---

## 9. F7 — Space weather risk & telemetry liveness

Two numeric derivations for satellite tracking: (a) a **risk label** + **stale** state from space
weather, (b) a **liveness score** for telemetry data. Both are pure functions with no external-service
dependency — the input is the last snapshot / last frame in the DB.

### 9.1 Parameters

| Symbol | Value | Unit | Note |
|---|---|---|---|
| `STALE_THRESHOLD_MINUTES` | 120 | min | If `now − observed_at` exceeds this, the snapshot is "Stale" (roadmap §F7: >2 hours). |
| `FUTURE_TOLERANCE_MINUTES` | 5 | min | Small source/host clock skew is clamped to age 0. A farther-future observation fails safe as `Unknown` + stale and cannot suppress refresh. |
| `SPACE_WEATHER_SYNC_MAX_AGE_HOURS` | 2 | hour | Startup and the 15-minute in-process timer refresh when the successful fetch stamp is this old. |
| `SPACE_WEATHER_RETRY_BACKOFF_MINUTES` | 10 | min | Prevents duplicate automatic calls while still allowing the next 15-minute timer tick to recover from a transient startup outage. Manual sync bypasses this backoff. |
| `LIVENESS_FRESH_DAYS` | 7 | day | Up to this age the liveness score ≥ 0.8 (decreases linearly to the floor). |
| `LIVENESS_DEAD_DAYS` | 30 | day | At and beyond this age the liveness score = 0. |
| `LIVENESS_FRESH_FLOOR` | 0.8 | — | The score is exactly this at day 7; above it between 0–7 days. |

### 9.2 Risk label (Kp / NOAA G-scale)

The risk level **mirrors** the NOAA geomagnetic-storm G-scale exactly (roadmap §F7: "consistent with
the label on the NOAA site"). Source priority:

1. **Primary — NOAA scale field:** if the snapshot's `geomagnetic_scale` is set, it is used directly. `scale_source = noaa`. NOAA `noaa-scales.json` returns this field as a **bare number** (`"0".."5"`); the parser accepts both the bare number and the `"G0".."G5"` prefixed form (`from_g_scale`).
2. **Fallback — derive from Kp:** if `geomagnetic_scale` is absent but `kp_index` is present, derive from the threshold below. `scale_source = derived`.
3. **Unknown:** if neither is present, `level = Unknown`, `scale_source = none`.

Kp → G-scale threshold (NOAA definition):

```
Kp < 5.0   → G0  (None / Quiet)
Kp = 5     → G1  (Minor)
Kp = 6     → G2  (Moderate)
Kp = 7     → G3  (Strong)
8 ≤ Kp < 9 → G4  (Severe)        # 8-, 8, 8+ NOAA notation
Kp ≥ 9     → G5  (Extreme)
```

Boundary equality: since `Kp` is real, the ranges are applied as `[5,6) → G1`, `[6,7) → G2`,
`[7,8) → G3`, `[8,9) → G4`, `[9,∞) → G5`, `(−∞,5) → G0` (floors the NOAA integer thresholds).

Operator label (UI label, 1:1 with level): G0 Quiet · G1 Minor · G2 Moderate · G3 Strong · G4 Severe ·
G5 Extreme. A geomagnetic storm mainly means increased Faraday rotation + auroral absorption risk for
VHF/UHF amateur tracking (linked to the §6.4 Faraday note); a warning, not a blocker.

### 9.3 Stale state

```
age_minutes = (now − observed_at) / 60        # observed_at RFC3339, UTC
stale       = age_minutes > STALE_THRESHOLD_MINUTES
```

If `observed_at` cannot be parsed, is more than 5 minutes in the future, or there is no snapshot,
the risk returns `Unknown` + `stale = true` (safe side: invalid/unknown data is not treated as
fresh). The Operator Brief applies the same fail-safe: any stale space-weather snapshot is scored
as `unknown` (`q_wx = 0.5`) and explicitly labelled stale; a cached G0 is never scored as fresh.

A NOAA response is successful only when at least one usable snapshot can be formed. Scale-only and
Kp-only snapshots are valid fallbacks, but a syntactically successful response with zero usable
observations fails. Snapshots and forecasts from one response are committed atomically. The last
attempt and last error are persisted separately from the last-success stamp for packaged-build
diagnostics; success clears the error.

### 9.4 Telemetry liveness score

A [0,1] score by the age of the last telemetry frame (roadmap §F7: "within 7 days → > 0.8, 30+ days →
0"). Requires **no token** — computed only from the recency of existing frames in the DB:

```
d = age_days(last_frame)                       # score = 0 if no last frame
d ≤ 7        → score = 1.0 − 0.2·(d / 7)        # d=0 → 1.0 ; d=7 → 0.8
7 < d < 30   → score = 0.8·(30 − d)/(30 − 7)    # d=7 → 0.8 ; d=30 → 0.0
d ≥ 30       → score = 0.0
```

Continuity: at d=7 both branches give 0.8 (continuous). The score decreases monotonically.

### 9.5 Sanity

- Kp 4.7 → G0 (Quiet); Kp 5.0 → G1; Kp 6.3 → G2; Kp 8.0 → G4; Kp 9.0 → G5.
- `geomagnetic_scale = "G3"` + Kp 5.0 → level G3 (the NOAA field overrides the Kp derivation; `scale_source = noaa`).
- observed_at = now − 119 min → `stale = false`; now − 121 min → `stale = true`.
- observed_at = now + 4 min → age 0 / normal risk; now + 6 min → `Unknown` + `stale = true`.
- last_frame age 0 days → liveness 1.0; 7 days → 0.8; 18.5 days → ≈0.4; 30 days → 0.0; no frame → 0.0.

**Status:** active (updated 2026-07-14). `core/space_weather/risk_model.rs` (§9.2-9.3) +
`core/telemetry/decision.rs` (§9.4) follow the canon; unit tests verify the boundary values.

---

## 10. Location detection — network constants

Assisted location entry (ADR 0012). **User-initiated only** — the app never calls these on
its own (offline-first); detection prefills the Settings form and saving stays manual.

| Constant | Value | Where | Rationale |
|---|---|---|---|
| `IP_GEOLOCATION_URL` | `https://ipwho.is/` | `core/location/detect.rs` | HTTPS, no API key (ADR 0012 D1) |
| `REQUEST_TIMEOUT` | 15 s | `core/location/detect.rs` | single small JSON lookup; generous for slow links |
| `MAX_RESPONSE_BYTES` | 64 KiB | `core/location/detect.rs` | normal response ≈ 1 KB; guards a misbehaving endpoint |
| `SYSTEM_LOCATION_TIMEOUT` | 20 s | `core/location/system.rs` | Wi-Fi positioning resolves in seconds; also bounds a cold GPS fix (the WinRT call has no own timeout) |

Rules:

- Coordinates from either source pass through the same `Location::new` range validation as
  manual entry (lat ∈ [−90, 90], lon ∈ [−180, 180]) **before** being offered to the operator;
  persistence always goes through `set_location`, so the save path validates again.
- IP detection is city-level and never reports altitude → `altitude_m = None`.
- The system source reports altitude only when the OS provides an altitude accuracy
  (otherwise the raw field is a meaningless 0 and is dropped).

**Status:** active (2026-07-05, settings-redesign sprint). `core/location/detect.rs` parser is
fixture-tested (success / provider-reject / missing field / out-of-range / malformed).

### 10.1 Response-size guards (all fetchers)

Every network fetcher bounds the response body with a named `MAX_RESPONSE_BYTES` constant
(2026-07-04 audit closure, applied 2026-07-11). The guard checks `Content-Length` before the
body read and the actual text length after it; oversize is a network error, never a partial
parse. Caps are an order of magnitude above the observed payloads:

| Constant | Value | Where | Observed payload |
|---|---|---|---|
| `MAX_RESPONSE_BYTES` | 64 KiB | `core/location/detect.rs` | ≈ 1 KB JSON |
| `MAX_RESPONSE_BYTES` | 2 MiB | `core/tle/fetcher.rs` | < 200 KiB per CelesTrak group |
| `MAX_RESPONSE_BYTES` | 1 MiB | `core/space_weather/fetcher.rs` | tens of KiB per SWPC product |
| `MAX_RESPONSE_BYTES` | 32 MiB | `core/satellite/satnogs.rs` | ~5 MB combined dumps (2026-05-27); oversize is a permanent (non-retryable) error |

---

## 11. Observer site geometry

Satellite-independent geometry derived from a saved ground-station `(lat, lon, alt)` — used by the
Settings > Location screen to summarize what the site can see. All functions are pure and live in
`core/observer.rs`; a spherical Earth is used (the site cares about degree-level context, not the
sub-metre ellipsoid detail that §4 needs). Constants:

| Symbol | Value | Unit | Source |
|---|---|---|---|
| R⊕ (spherical Earth radius) | 6 378.137 | km | WGS84 a (§2), spherical approximation |
| r_geo (geostationary orbit radius) | 42 164 | km | GEO altitude 35 786 km + R⊕ |

### 11.1 Horizon depression (dip) angle

- **Purpose:** how far below the astronomical horizon the true horizon sits, given site altitude
  `h` — a quick read on the elevation advantage of a raised station.
- **Input:** `alt_m` (site altitude, clamped to ≥ 0 for this geometry).
- **Output:** `dip_deg` ≥ 0.
- **Formula:** `θ_dip = acos( R⊕ / (R⊕ + h) )`, with `h = max(0, alt_m) / 1000` km.
- **Verification (§11.5):** 100 m → 0.321°; 0 m → 0°.

### 11.2 Line-of-sight horizon range

- **Purpose:** great-circle-ish distance to the geometric horizon from altitude `h` (how far the
  site "sees" at 0° elevation, ignoring refraction and terrain).
- **Input:** `alt_m` (clamped to ≥ 0).
- **Output:** `range_km` ≥ 0.
- **Formula:** `d = sqrt( h · (2·R⊕ + h) )`, `h` in km.
- **Verification (§11.5):** 100 m → 35.72 km.

### 11.3 Geostationary-belt elevation

- **Purpose:** elevation of a geostationary satellite `Δλ` degrees away in longitude, from a site
  at latitude `φ` — and the best-case (same-meridian) value, which tells the operator how usable
  the GEO belt is at their latitude.
- **Input:** `lat_deg` (φ), `dlon_deg` (Δλ, longitude offset to the sub-satellite point).
- **Output:** `el_deg` (may be negative → below the horizon, not visible).
- **Formula:**
  ```
  cos β = cos φ · cos Δλ            // central angle observer↔sub-satellite point
  el    = atan2( cos β − R⊕/r_geo , sin β )
  ```
- **Max elevation:** `geo_max_elevation(φ) = geo_elevation(φ, 0)` (satellite on the site meridian).
- **Refraction/terrain ignored** (consistent with §5.8 being applied only in the pass planner).
- **Verification (§11.5):** φ = 41.0082° (Istanbul), Δλ = 0 → 42.6°.

### 11.4 GEO visibility latitude limit

- **Purpose:** the latitude beyond which the GEO belt is never above the horizon.
- **Output:** `geo_visible(φ) = geo_max_elevation(φ) > 0`.
- **Limit:** `el = 0` when `cos φ = R⊕/r_geo` → `φ ≈ 81.30°`; above this GEO is unreachable.

### 11.5 Maidenhead grid locator

- **Purpose:** the amateur-radio grid square of the site (station identity, station-details card).
- **Input:** `lat_deg` ∈ [−90, 90], `lon_deg` ∈ [−180, 180].
- **Output:** 6-character locator (field pair + square pair + subsquare pair).
- **Formula (IARU convention):** shift to `lon' = lon + 180 ∈ [0, 360)`, `lat' = lat + 90 ∈ [0, 180)`;
  field = `A–R` in 20°/10° cells, square = `0–9` in 2°/1° cells, subsquare = `a–x` in 5′/2.5′ cells.
  Indices are clamped to their valid ranges so the antimeridian/pole edges do not overflow.
- **Verification (§11.6):** (0, 0) → `JJ00aa`; (41.0082, 28.9784) → `KN41` prefix (Istanbul).

### 11.6 Sanity (implemented — measured values)

| Quantity | Input | Value |
|---|---|---|
| Horizon dip | 100 m | 0.321° |
| Horizon range | 100 m | 35.72 km |
| GEO max elevation | φ = 41.0082° | 42.6° |
| GEO visibility limit | — | φ ≈ 81.30° |
| Grid locator | (0, 0) | `JJ00aa` |
| Grid locator | Istanbul | `KN41…` |

**Status:** active (2026-07-06, settings sprint — Location screen redesign). Pure functions in
`core/observer.rs`, unit-tested against the values above. Exposed via `get_site_analysis` IPC.

---

## 12. Quick Track — live tracking snapshot enrichment

The live tracking loop emits one `TrackingSnapshot` per tick. Beyond az/el/range it carries a
range-rate, a sub-point altitude and a pass phase so the operator screen can show Doppler and pass
context from real data (ADR 0013). All three derive from data SGP4 already produces; no new
propagation model is introduced. Code: `core/tracking.rs::snapshot_from_parts`.

### 12.1 Live range rate

- **Purpose:** instantaneous slant-range rate, feeding live Doppler (§6.2) and the pass phase (§12.3).
- **Input:** slant range at `t ± Δt` (km).
- **Output:** range rate (km/s).
- **Formula:** central difference — `ṙ = (range(t+Δt) − range(t−Δt)) / (2·Δt)`.
- **Constants/Parameters:** `RANGE_RATE_DT_SEC (Δt) = 1.0 s`.
- **Sign:** `ṙ > 0` receding (range growing), `ṙ < 0` approaching — the **same convention as the §6.2
  Doppler shift**, so live Doppler reuses `doppler_shift_hz` directly.
- **Tolerance:** numeric differentiation; adequate for a display read-out (sub-Hz Doppler error at
  UHF). Analytical SGP4 range-rate is deferred, matching the §6 Doppler curve.
- **Source:** finite-difference derivative; same method as §6 Doppler curve.
- **Added:** Sprint 2026-07 (Quick Track). **Status:** active.

### 12.2 Satellite altitude (sub-point)

- **Purpose:** geodetic altitude of the sub-satellite point for the live read-out.
- **Formula:** `altitude = ecef_to_geodetic(teme_to_ecef(r, t)).alt` — reuses §4 (TEME→ECEF) and the
  §7.2 sub-point geodetic conversion; no new math.
- **Output:** altitude above the WGS84 ellipsoid (km).
- **Added:** Sprint 2026-07 (Quick Track). **Status:** active.

### 12.3 Pass phase

- **Purpose:** one-word pass context for the live read-out and the polar view.
- **Formula:**
  ```
  if elevation < 0°        → BelowHorizon
  else if range_rate < 0   → Approaching
  else                     → Receding
  ```
- **Note:** at the culmination (TCA) `range_rate` crosses zero; the exact `≥ 0 → Receding` boundary
  is a display convention, not a measurement.
- **Added:** Sprint 2026-07 (Quick Track). **Status:** active.

### 12.4 Live Doppler (derived, no new formula)

Live Doppler is **not** a separate calculation: given §12.1 range-rate and the selected RF profile
frequency, the UI uses the existing §6.2 `doppler_shift_hz` / `observed_frequency_hz`. Recorded here
only to state that no second Doppler path exists (consumed by the RF & Doppler card, M5).

### 12.5 Sanity (implemented — measured values)

ISS (ZARYA), TLE epoch `2024-001.5`, observer Istanbul (41.0082°, 28.9784°, 35 m). Values are the
invariants asserted by the `core/tracking.rs` unit tests (not a single fabricated reading):

| Quantity | Instant | Asserted |
|---|---|---|
| Altitude (sub-point) | epoch | ∈ [150, 600] km (LEO band) |
| Range-rate sign vs range trend | epoch + 5 min | agree (`ṙ > 0 ⇔ range(t+1s) > range(t−1s)`) |
| Pass phase | epoch | consistent with elevation + range-rate sign |

**Status:** active (Sprint 2026-07, Quick Track M1). Pure derivation in
`core/tracking.rs::snapshot_from_parts`, unit-tested; emitted on the `tracking_update` event.

---

## 13. Startup lifecycle — timing constants

Alpha.2 startup P0 (task 2026-07-12 §10): the splash window is created **hidden**
(`visible: false` in `tauri.conf.json`) and revealed from `begin_startup` only after its themed
HTML has reached two compositor frames, because a visible-at-creation WebView2 window presents a
white HWND for the whole engine cold start. The main window is likewise created hidden and is
maximized + shown only after the React shell reports two painted frames (`complete_startup`).

| Constant | Value | Where | Rationale |
|---|---|---|---|
| `SPLASH_REVEAL_FALLBACK` | 4 s | `src-tauri/src/lib.rs` | Safety net: if the splash frontend never runs (broken bundle → no `begin_startup`), reveal the splash anyway so the process is never windowless. Well past a normal WebView2 cold paint (≈1–2 s), well before the frontend failure timer below. |
| `FAILURE_DELAY_MS` | 15 s | `frontend/public/startup.js` | If neither the ready signal nor a fatal status arrives, the startup surface switches to its error state with an Exit action; bounds a silent hang. |

**Status:** active (2026-07-12, alpha.2 startup P0).

## Change history

- 2026-07-14 — Startup data-refresh hardening: §7.1 TLE fetch cadence changed 24 h → 2 h,
  independent element-epoch warning changed 72 h → 24 h, and provider throttle / completeness
  floors / non-destructive atomic apply rules were canonized. §8.7 now treats stale space
  weather as unknown for scoring. §9 gained the 5-minute future-clock tolerance, automatic
  refresh lifecycle, zero-usable-response rejection, atomic NOAA write and persistent attempt/error
  diagnostic contract.
- 2026-07-12 — Canon↔core conformance audit (alpha.2): (1) §6.4 orthogonal-linear cap — code
  aligned to the canon 25 dB (was 30 dB in `loss_models.rs`); constant names in the canon now
  mirror the code; the unverifiable ITU-R BO.652 attribution dropped; arbitrary-Δθ formula
  explicitly marked forward-spec. (2) §6.6 required-SNR table consolidated into
  `core/analysis/link_budget.rs::required_snr_for_mode` (single source; AFSK1k2 corrected
  10 → 8 dB per canon; CW 3 dB and FSK/GMSK 10 dB canonized) and satellite TX defaults
  (1 W / 0 dBi / assumed LHCP) canonized. (3) §8.7 TLE-expired gate got its missing numeric
  definition (`TLE_EXPIRED_HOURS = 168`) and is now actually wired in `get_operator_brief`
  (was hardcoded `false`). (4) Doc backfills: §4 Julian-date algorithm (Meeus eq. 7.1),
  §5.1 `min_elevation_clamp`, §5.4 general-Lagrange TCA implementation note, §6.2 uplink
  helper location fixed (frontend `correctedUplinkHz`) + Doppler sampling bounds,
  §7.2 pole-altitude fallback note corrected. Literature check: GMST/WGS84/Bowring/NOAA
  G-scale/FSPL/Maidenhead/GEO geometry all confirmed against current references.
- 2026-07-12 — Alpha.2 startup P0: §13 added — hidden-splash reveal lifecycle with
  `SPLASH_REVEAL_FALLBACK` (4 s) and the splash failure timer `FAILURE_DELAY_MS` (15 s).
  Root cause of the persistent white flash: the splash WebView2 window was visible at creation
  and showed a white HWND during engine cold start; CSS/alpha/React changes act after that
  interval and could never fix it. Main window now starts maximized on handoff.
- 2026-07-11 — Alpha release hardening (ADR 0014, 2026-07-04 audit closure): §10.1 added —
  named `MAX_RESPONSE_BYTES` guards on the TLE (2 MiB), space-weather (1 MiB) and SatNOGS
  (32 MiB) fetchers, matching the existing location-detect pattern. Startup snapshot seeding
  now pre-checks table population (`snapshot::needs_seed`) before parsing the bundled JSON.
- 2026-07-11 — Alpha.1 security pass: §5.1 gained `pass_duration_max_hours` (24 h) and
  `feasibility_max_passes` (200) — caller-supplied pass windows (`get_pass_track`,
  `get_doppler_curve`, rotor brief/feasibility) and the feasibility batch size are now clamped at
  the IPC boundary via a shared `validate_pass_window` guard (2026-07-04 audit follow-up; no
  orbital math changed).
- 2026-07-11 — Amateur-only default extended + multi-group source bug fixed: `tle::repo::list_summaries`
  gained `amateur_only`, threaded through `visible_satellites`/`sky_schedule` and the
  `list_satellites`/`list_visible_satellites`/`list_all_passes` commands — Quick Track, RF Planner,
  Satellite Passes pickers and Pass Planner's schedule now default to amateur-only too (§7.6). Root
  cause of a missing-ISS report: `CelestrakGroup::ALL` synced `Amateur` before `Visual`, so ISS's
  `source` tag got overwritten; `ALL` now ends with `Amateur` (§7.1) so it always wins. Snapshot
  builder script mirrors the same order/dedup. New shared const `DEFAULT_AMATEUR_ONLY`. B-017 opened
  for the residual many-to-many-table robustness gap.
- 2026-07-11 — Catalog amateur-only default: §7.6 SQL gained `amateur_only` (default `true`,
  `t.source = 'celestrak/amateur'`); root cause + known multi-group gap documented in §7.6 notes.
  No new fetch/schema — reuses the `source` tag `sync::Dataset::Tle` already writes.
- 2026-07-09 — Pass Planner sprint: §5.9 added — all-sky pass schedule (batch `find_passes_overlapping_now` across every TLE-backed satellite; no new math). §5.1 gained `hours_ahead_max` (168 h), `schedule_hours_max` (48 h) and `schedule_min_max_el` (10°); input clamps added to the pass commands (2026-07-04 audit item).
- 2026-07-06 — Quick Track redesign (ADR 0013, M3): §7.7 added — satellite footprint (horizon circle) via Earth-central angle λ = acos(R⊕/(R⊕+h)) + spherical destination-point ring; `FOOTPRINT_POINTS_DEFAULT = 72`. Pure `core/orbit/ground_track.rs::footprint_ring`, exposed through `get_ground_track`.
- 2026-07-08 — Dynamic TLE sync: §7.1 gained `tle_sync_max_age_hours` (24 h) — runtime CelesTrak refresh threshold for `Dataset::Tle` (startup auto-sync + catalog "Sync now" chain). Root cause: TLEs were only ever seeded from the bundled snapshot and aged indefinitely (observed 1000+ h).
- 2026-07-06 — Quick Track redesign (ADR 0013, M1): §12 added — live tracking snapshot enrichment: range-rate (central difference, Δt = 1 s, §6.2 sign convention), sub-point altitude (§4/§7.2 reuse), pass phase (elevation + range-rate sign). No new propagation model; live Doppler reuses §6.2.
- 2026-07-06 — Settings sprint (Location screen redesign): §11 added — observer site geometry (horizon dip + range, GEO belt elevation + visibility limit ~81.3°, Maidenhead grid locator); constants R⊕ 6378.137 km, r_geo 42164 km. Pure `core/observer.rs`, exposed via `get_site_analysis`.
- 2026-07-05 — Settings redesign sprint: §10 added — location detection network constants (ipwho.is 15 s / 64 KiB, system fix 20 s) + validation rules (ADR 0012).
- 2026-06-16 — F9: §8.9 added — serial transport constants (read timeout 500 ms / retry 3 / watchdog 5 s / baud canon).
- 2026-06-06 — F8.0 (ADR 0010, generic rotor): §8 rewritten as parametric canon (8.1 parameters, 8.2 quantization/deadband/protocol scale, 8.3 peak angular rate + feasibility, 8.4 overlap-aware az-wrap, 8.5 flip, 8.6 pre-position, 8.7 brief score 0-100 + gates, 8.8 sanity); forward-spec constants named; G-5500 constants removed (axis-parametric).
- 2026-05-28 — F7 risk line: §9 (9.1-9.5) added — space weather risk label (NOAA G-scale primary, Kp fallback), STALE_THRESHOLD_MINUTES=120, telemetry liveness score.
- 2026-05-28 — F6 close: §6 verified against the code (`core/analysis/{loss_models,doppler,link_budget}.rs` +25 unit tests; sanity FSPL 143.31 dB, Doppler ±9.93 kHz, pol 3.01 dB, noise floor −129.24 dBm); UI margin color convention added to §6.6.
- 2026-05-28 — F6 open: §6 filled with 7 subsections; §2 general constants gained `k_B`, `T_0=290 K`, `−174 dBm/Hz`.
- 2026-05-27 — F5 planning: §7 (7.1-7.6) added — ground track, dateline split, equirectangular, frequency mapping, catalog search.
- 2026-05-27 — F4 planning: §5 (5.1-5.8) added.
- 2026-05-27 — F2 backfill: §4 (TLE epoch, SGP4, GMST, TEME→ECEF, geodetic→ECEF, ECEF→ENU→az/el) added.
- 2026-05-27 — Skeleton, §1 protocol, §2 constants, §3 mapping.
