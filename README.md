# Satellite1 Top Plate with closed LED ring (no multi-material system needed)

*[Deutsche Version](README.de.md)*

**A top plate for the Satellite1 squircle enclosure with the LED diffuser printed in place. Nothing to insert, nothing to jam, just one filament change.**

## Why?

In the single-material version, the top plate and the transparent diffuser ring are printed separately, and the ring is then pressed into the groove. That did not work for me: the ring would not fit and buckled into a loop when I pressed it in.

The dimensions explain it. In the project file, ring and groove are exactly the same size (outer diameter about 86.28 mm each), and the ring also has a snap bead that sticks out 0.25 mm per side. Small printing tolerances are then enough to make the thin ring too long for the groove, so it buckles.

## What is different?

- The ring groove is closed on the visible side by a 0.6 mm thick window. Behind it, the groove stays open for the light of the LEDs.
- The first 0.6 mm of the whole plate are printed in transparent filament, the rest in the enclosure color.
- Buttons, button gaps and all other openings of the top plate are unchanged.
- 11 solid colored layers (about 0.9 mm) sit on top of the transparent part, so the infill pattern does not show through.
- Based on the current top plate with gasket support (as of 2026-12-29).

The separate diffuser ring is no longer needed.

## Files

| File | Purpose |
|---|---|
| `Sat1.x Top Plate - closed LED ring.3mf` | OrcaSlicer project, ready to slice, including the pause for the filament change |
| `source/LED ring window 0.6 mm.stl` | The added window on its own |
| `source/Sat1.x - Top Plate (original geometry).stl` | The unmodified top plate in print orientation, aligned with the window |
| `source/Sat1.x - Top Plate single material (original).step` | Original CAD file from FutureProofHomes |
| `LICENSE.txt` | CERN-OHL-S-2.0 |

**Using another slicer:** load both STL files together as *one object with multiple parts*, do not move them, and add a pause before the layer that starts at 0.6 mm.

## How to print

1. Open the 3MF file in OrcaSlicer and select your own printer and filament.
2. Start with **transparent PETG**. The visible side faces the bed.
3. After 0.6 mm, before the layer at 0.68 mm, the printer pauses. Check in the preview that the pause is shown there.
4. Change to **PETG in your enclosure color**, purge well, clean the nozzle and resume.

| Setting | Value |
|---|---|
| Nozzle | 0.4 mm |
| Layer height | 0.08 mm, first layer 0.2 mm |
| Supports | none |
| Brim | 3 mm |
| Bottom shell layers | 17 |
| Material | about 57 g, of which about 8 g transparent |
| Print time | about 3 h 30 min plus filament change, pause after about 25 min (Creality K1C, slicer estimate) |

## Good to know

- **Use PETG for both filaments.** PLA and PETG bond poorly, and the buttons consist of both layers.
- Dry the transparent PETG first, so that stringing does not clog the button gaps.
- If you use a different layer height, set the pause to 0.6 mm again. If your printer does not know the `PAUSE` command, add the pause again in your slicer.
- The whole top surface gets a clear layer. A slight glow next to the ring is possible.

## Status

The file slices in OrcaSlicer without warnings. **A test print is still pending.**

## Source and license

Original: **Satellite1-Enclosures by FutureProofHomes** and the project's contributors (including G4Cab and alextrical)
https://github.com/FutureProofHomes/Satellite1-Enclosures

Template used: "Sat 1.x Enclosure large - singlematerial (Orca Slicer Projectfile).3mf" from the folder "OEM Enclosures/Satellite1.1 Smart Speaker Enclosure Kit", as of 2026-12-29.

The original and this modification are licensed under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)**, see [LICENSE.txt](LICENSE.txt).

**Changes, 2026-12-31:** closed the LED ring groove with a 0.6 mm window, added a pause for the filament change, increased the solid bottom layers to 17, set the brim to 3 mm. Print settings are for a Creality K1C.

This is an unofficial modification and not a FutureProofHomes product. It is provided without any warranty.
