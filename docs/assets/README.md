# README screenshots

The images in this folder are captured from a running build against live data. Nothing here is
mocked, staged or edited: the numbers in each frame come from the propagator, the RF model and
the providers that were online at capture time.

## The current set

Captured 2026-09-04 from a `cargo tauri dev` build in the Dark theme, at a 1440 px-wide viewport
and 2× device scale, from a station in Istanbul (41.0082 N, 28.9784 E, 100 m). TLE data was
7–9 hours old and space weather 37 minutes old at capture.

| File | Screen | What it shows |
|---|---|---|
| `quick-track.png` | Quick Track | A pass of CUTE-1 (CO-55) in progress at 49.2° elevation. |
| `pass-planner.png` | Pass Planner | 59 passes across 52 satellites, with GREENCUBE (IO-117) selected. |
| `satellite-passes.png` | Satellite Passes | OSCAR 7 (AO-7): eight passes in 24 h, sky track for the 19:32 window. |
| `rf-planner.png` | RF Planner | The same AO-7 pass on Mode U/V (B): +18.8 dB margin, ±2.7 kHz Doppler. |
| `operator-brief.png` | Operator Brief | The same AO-7 pass scored 95/100. |
| `catalog.png` | Catalog | OSCAR 7's transponder list and its ±50 min ground track. |

Four of the six deliberately follow one pass, so a reader can trace the same numbers from the
schedule to the readiness verdict.

Dates and times render in the operating system's locale. This set was captured with an English
locale so the frames stay consistent with the English interface.

## Capture rules

Follow these when replacing the set.

1. Use a real build, not a mock or a fixture. `cargo tauri dev` is fine; the point is that the
   data is real.
2. Set a real observer location in Settings first, then run Catalog sync and let the TLE refresh
   finish. The catalog header must read `fresh`, and the satellite's TLE age must be under 24 h.
3. Keep one theme and one viewport width for the whole set.
4. Sanity-check the physics in the frame before keeping it:
   - the sky track runs from the AOS marker to the LOS marker without a discontinuity, and its
     start and end bearings match the azimuths printed beside the pass;
   - slant range agrees with the altitude and elevation shown;
   - Doppler shift agrees with the range rate at the displayed downlink frequency
     (`Δf = f · ṙ / c`);
   - a value that appears on two screens — an RF margin, a maximum elevation — reads the same on
     both.
5. Do not capture station identity: crop or reset anything showing a private location, callsign
   or serial-device identifier.
6. Update the table above and the captions in [`README.md`](../../README.md), which quote the
   numbers visible in each image.
