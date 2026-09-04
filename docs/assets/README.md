# README screenshots

The README image blocks are commented out until this folder holds a set of screenshots
captured from a **real** session. An earlier set was removed because it had been captured
against unrepresentative data, which made the orbital visualizations misleading.

## Capture rules

1. Use an installed release build (or `cargo tauri build` output), not `cargo tauri dev`.
2. Set a real observer location in Settings before capturing anything.
3. Run **Catalog sync** and let the TLE refresh finish. The catalog header must read
   `fresh`, and the satellite's TLE age must be under 24 hours.
4. Sanity-check the numbers in the frame before keeping it:
   - the sky track runs from the AOS marker to the LOS marker without a discontinuity, and
     its start/end bearings match the azimuths printed next to the pass;
   - slant range is consistent with the altitude and elevation shown;
   - Doppler shift matches the range rate for the displayed downlink frequency.
5. Keep one theme for the whole set (the README caption used to say Dark) and one window
   size, maximized, so the images line up in the gallery.
6. Do not capture station identity: crop or reset anything showing a private location,
   callsign or serial-device name.

## Expected files

| File | Screen | What it should show |
|---|---|---|
| `quick-track.png` | Quick Track | A live pass in progress: sky track, live az/el, Doppler-corrected tuning, readiness score. Used as the README hero image. |
| `pass-planner.png` | Pass Planner | The all-sky schedule with quality presets and a pass detail panel open. |
| `satellite-passes.png` | Satellite Passes | One satellite in depth: polar sky track plus the scored upcoming-pass list. |
| `rf-planner.png` | RF Planner | Link margin verdict, Doppler span and the full Doppler tuning curve. |
| `catalog.png` | Catalog | Satellite list with transmitter profiles and the ground-track map. |

## After adding the files

Uncomment the two `SCREENSHOT SLOT` blocks in [`README.md`](../../README.md). The image
paths and alt text are already written; nothing else needs to change.
