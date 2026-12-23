# BadgePirates_Common_Library

Common KiCAD Library, FootPrint, and logos

## Status

Maintained

## Footprint rules (Nexus 67d5154c, 2026-12-23)

Two battery-holder footprints on this library were wrong while the boards "looked right" in KiCad.
The rules that would have caught both:

1. **Copy a working board's footprints first.** If a board of ours was fabbed and worked, lift its
   pads (position, size, drill, mask/paste) into the library. Do not redraw from a datasheet.
2. **The original gerber is master.** Where a library footprint and a gerber from a built, working
   board disagree, the gerber wins. Prove it by reading pad geometry from the gerber/drill files
   (not from the KiCad project) and tabulating delta per pad.
3. **Search GitHub gerbers before redrawing** (the original SAO PowerBrick came from
   `Misc_8266DevBoards`, `Gerber/SingleSAOPowerBrick_gerber.zip`).
4. **Read the maker's drawing for conductors, not just outline.** One piece of metal means one net:
   BAT-HLD-001 is a single phosphor-bronze part, so both side feet are the same pad 1.
5. **Say which dimension convention you used** (centre-to-centre vs outer edge); TE's 21.0 on
   BAT-HLD-001 rev E1 is pad centre to pad centre.

## Known footprint exceptions

- `BadgePiratesFootprint.pretty/BatteryHolder_TE_BAT-HLD-001_CR2032.kicad_mod` — corrected 2026-12-23.
  Pad 1 = BAT+ (two side pads 2.5 x 5.1 at +/-11.45, same net), pad 2 = GND (exposed d17.8 disc
  under the cell, mask opening, NO paste; use ENIG). Copied from the original v1.69bis
  SingleSAOPowerBrick gerbers. The earlier two-pad (+/-9.6) land pattern shorted the cell and must not be used.
  Proof and per-pad table: `hardware/SAO-PowerBrick/cad/PCBWay_v2.1f_qty10/proof/` in agent-repo.
- `BadgePiratesFootprint.pretty/Badgelife-SAOv169-BADGE_Side_F.SLK.kicad_mod` — square pad is now
  pad 1 (VCC), all pads round 1.6 mm / drill 1.05, matching the original v1.69bis gerbers. Positions
  unchanged. `...SAO_Side_B.SLK` still has the square on pad 2; it was NOT touched here.

- `BadgePiratesFootprint.pretty/Proto_TFT.kicad_mod` — 14-pin TH header, generic
  pad names only (1-14), no manufacturer part number, no silkscreen ID, no 3D
  model block. Source part is unidentified (checked twice, 2026-10-04/06; no
  git history shows a prior assignment). Not currently referenced by any board
  in this workspace (`grep -rl Proto_TFT` across /Users/kevinb/Code returns
  nothing) — not fab-blocking. Exempted from the 3D-model/part-ID gate as a
  placeholder footprint until someone identifies the physical part it was
  pulled from (board, datasheet, or part in hand). Nexus 7514f363.
