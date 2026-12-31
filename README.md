# 16x card

[![The 16x card in 3D. Click to open.](outputs/preview.png)](https://j-mosco.github.io/16x-card-hardware-dev/)

### 👉 [Open the 3D view](https://j-mosco.github.io/16x-card-hardware-dev/)

Starting point for making your own plug-in card for the [open source robot controller](https://github.com/ExcessiveOverkill/controller-hardware-dev).

| | |
|---|---|
| Status | **Do not order yet.** The schematic is under review and is newer than the board file. The board needs *Update PCB from Schematic* and some new routing |
| Size | 85 × 100 mm, 4 layers |
| Parts | 43, $15.52 |

## Files

**[source](source)**: what you edit
- `kicad/`: the design. Open `16x Card Module.kicad_pro` in KiCad 10.
- `board.json`: the text in the 3D view

**[outputs](outputs)**: what comes out. These files are older than the schematic and will be rebuilt when it is finished.
- `gerbers.zip`: for a PCB factory
- `bom.csv`: parts list.
- `assembly/`: for having a factory solder the parts on
- `3d-model.step`: the board, for CAD
- `schematic.pdf`: the schematic

## Changed from the original

- VBAT of the microcontroller is now on 3.3 V, with one new via next to it
- C13 is a 50 V part, because it sits on 24 V
- C14 is a part that fits its pads

This repo uses the same layout as the [serial module](https://github.com/J-Mosco/serial-module-hardware-dev). The [tools](https://github.com/J-Mosco/16x-card-hardware-dev/tree/gh-pages/tools) rebuild `outputs` and the 3D view from `source`.

Designed by [Excessive Overkill](https://github.com/ExcessiveOverkill). Copied from [controller-hardware-dev](https://github.com/ExcessiveOverkill/controller-hardware-dev), commit e2a2458. [License](license.md): CERN-OHL-W v2.
