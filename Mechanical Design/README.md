# Arches — Mechanical Design

Arches rev-A: Jetson Orin NX/Nano + STM32F767 robotics carrier and enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Arches enclosure, 3D view](images/Arches-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 218.0 x 157.0 x 58.0 mm |
| Parts | cam-slot-cover, fan-shroud, lid, pwr-plunger, tray |
| Model | Arches-Enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| tray | 1 | 6061-T6 CNC |
| lid | 1 | 6061-T6 CNC (6063-T5 extrusion option) |
| pwr-plunger | 1 | POM-C machined |
| cam-slot-cover | 1 | 6061-T6 1.5 mm + closed-cell EPDM |
| fan-shroud | 1 | PA12 FR MJF (fan kit option) |
| ptm7950 | 1 | Honeywell PTM7950 0.25 mm |
| gap-pad-nvme | 1 | Bergquist TGP 3000 1.5 mm |
| gap-pad-wwan | 1 | Bergquist TGP 3000 2.0 mm |
| light-pipe-3mm | 6 | Bivar flanged light pipe 3 mm x 31.3 mm |
| light-pipe-2mm | 6 | Bivar flanged light pipe 2 mm x 31.3 mm |
| sma-bulkhead | 5 | SMA-F D-cut bulkhead + MHF4 150 mm pigtail |
| rpsma-bulkhead | 2 | RP-SMA-F D-cut bulkhead + MHF4 pigtail |
| lid-screw | 14 | M3 x 8 ISO 14581 A2 + Loctite 243 |
| pcb-screw | 5 | M3 x 8 ISO 14580 A2 + serrated washer |
| module-screw | 2 | M2.5 x 3.7 pad head |
| o-ring-set | 8 | EPDM bulkhead O-rings |
| window-gasket-set | 1 | Poron 4701-30 1.0 mm die-cut |
| fan-ext-connector | 1 | M8 A-coded 4-pin panel connector + cap |
| dust-cap-set | 1 | USB-C/USB-A/DP/RJ45/M12/GH/Micro-Fit/FAKRA caps |
| rst-boot | 1 | Silicone pinhole membrane boot |
| rating-label | 2 | Brady B-423 / 3M 7871 UL 969 |
| fan-40mm | 2 | Sunon MF40100V2-1000U-A99 (fan kit option) |

The full list is in [`Arches-mech-bom.csv`](Arches-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 01 | Envelope matches YAML/ME parameters | PASS |
| 02 | All manufactured parts present as solids | PASS |
| 03 | Real PCB STEP imported and aligned to YAML origin | PASS |
| 04 | PCB rests on 5 bosses and 2 ledges with YAML clearances | PASS |
| 05 | Every edge connector window exists, centred, sized and webs >= 1.2 mm | PASS |
| 06 | All panel bulkhead / FAN_EXT / CSI slot openings exist | PASS |
| 07 | Every YAML LED has a light-pipe hole in the lid | PASS |
| 08 | Thermal pedestal gaps give 20-40 % pad compression and 0.05-0.15 mm bond line | PASS |
| 09 | No solid interference between real PCB STEP and manufactured parts | PASS |
| 10 | PCB connectors align to windows; vertical drop-in and tool access verified | PASS |
| 11 | Screw engagements >= 1.5 x D and lid screw lugs clear of windows | PASS |

## Folder guide

| Path | Contents |
|---|---|
| `*.FCStd` | FreeCAD parametric enclosure model |
| `*.step` | Part and assembly STEP models |
| `*.stl` | Part STL meshes |
| `*mech-bom.csv` | Mechanical bill of materials |
| `drawings/` | 2D drawings of each part and the assembly (PDF) |
| `labels/` | Label and legend artwork (PDF/SVG) |
| `reference/` | The board's STEP model the enclosure was fitted against |
| `fit-check.txt` | Board-to-enclosure fit check results and assumptions |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the electrical folder) |

## Drawings

- [`Arches-assembly-instructions.pdf`](drawings/Arches-assembly-instructions.pdf)
- [`cam-slot-cover.pdf`](drawings/cam-slot-cover.pdf)
- [`fan-shroud.pdf`](drawings/fan-shroud.pdf)
- [`lid.pdf`](drawings/lid.pdf)
- [`pwr-plunger.pdf`](drawings/pwr-plunger.pdf)
- [`tray.pdf`](drawings/tray.pdf)

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open the `.FCStd` model in FreeCAD, or start from the STEP files in any CAD tool.
2. Change the enclosure to match your board: outline, openings and mounting positions.
3. Replace `reference/*.step` with your own board's STEP export from Electrical Design/3d/ and check the board against the enclosure for interference.
4. Keep `interface.yaml` identical in both folders; it is the contract between them.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
