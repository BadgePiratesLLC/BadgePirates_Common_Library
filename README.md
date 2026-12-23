# BadgePirates_Common_Library

Common KiCAD Library, FootPrint, and logos

## Status

Maintained

## Known footprint exceptions

- `BadgePiratesFootprint.pretty/BatteryHolder_TE_BAT-HLD-001_CR2032.kicad_mod` — **DO NOT USE** (2026-12-22).
  BAT-HLD-001 is ONE piece of phosphor bronze: both side feet and the spring fingers touch the
  cell + face, so the two-pad (+/-) land pattern on master shorts the cell, has no exposed minus
  pad under the cell, and puts the pads 0.9 mm off the feet. Corrected pattern (both side pads
  BAT+, exposed GND disc, no paste) is on branches `bucky/bat-hld-001` and
  `bucky/bat-hld-001-e1` and is NOT merged until Carla's independent PASS. Nexus 67d5154c.

- `BadgePiratesFootprint.pretty/Proto_TFT.kicad_mod` — 14-pin TH header, generic
  pad names only (1-14), no manufacturer part number, no silkscreen ID, no 3D
  model block. Source part is unidentified (checked twice, 2026-10-04/06; no
  git history shows a prior assignment). Not currently referenced by any board
  in this workspace (`grep -rl Proto_TFT` across /Users/kevinb/Code returns
  nothing) — not fab-blocking. Exempted from the 3D-model/part-ID gate as a
  placeholder footprint until someone identifies the physical part it was
  pulled from (board, datasheet, or part in hand). Nexus 7514f363.
