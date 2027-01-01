# Arches-Hardware-Reference-Design

NVIDIA Jetson Orin NX/Nano carrier board with an STM32F767 co-processor, and its enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Arches board](Electrical%20Design/images/Arches-pcb.png)

## Features

- Jetson Orin NX/Nano module socket; 9-36 V input
- M.2 sockets: M-key NVMe (PCIe x4), E-key Wi-Fi, B-key 5G with SIM
- Gigabit Ethernet and 2.5 Gigabit Ethernet on M12, USB hubs, DisplayPort, 2x CSI camera connectors
- STM32F767ZIT6 with BMI088 motion sensor and ZED-F9P GNSS; 8 PWM outputs and 4 encoder inputs
- CAN FD, 2 isolated CAN, RS-485 and RS-232, 4 digital inputs, 4 low-side outputs
- Dual-channel emergency-stop circuit with force-guided relays
- Two build variants: `STD`, and `FULL`, which adds 4x GMSL2 cameras (MAX96712), eSIM

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **Clean tool reports only.** ERC and DRC report no violations and no unconnected items. That does not show that a built board works.
- The emergency-stop circuit is a reference design. No safety assessment or certification is recorded here.
- **Open values.** 43 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

## Design data

| Item | Value |
|---|---|
| Board | 8-layer, 210 x 145 mm, 1.6 mm thick |
| Schematic | 15 sheets, 398 parts, 705 nets |
| BOM `STD`, lines / placed parts | 293 / 378 |
| BOM `FULL`, lines / placed parts | 310 / 396 |
| ERC | 0 violations |
| DRC | 0 violations, 0 unconnected items |
| Enclosure | 218 x 157 x 58 mm |
| Fit check | 11 of 11 checks pass |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-arches/Arches-Hardware-Reference-Design.git
cd Arches-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Arches.kicad_pro`](Electrical%20Design/kicad/Arches.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Arches-Enclosure.FCStd`](Mechanical%20Design/Arches-Enclosure.FCStd) in FreeCAD |
| Board and enclosure together | [`Arches-assembly.step`](Mechanical%20Design/Arches-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Arches.ipc2581.xml`, `fab/Arches-odb.zip` |
| Electrical test netlist | `fab/Arches.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Arches-rev-A-bom-STD.csv`, `bom/Arches-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Arches.step`, `3d/Arches-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Arches-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Arches-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

The diagram shows no confirmed code or configuration connection to another Arches repository. The design is the physical carrier for a Jetson module and an STM32F767 co-processor.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [som-pin-usage.md](Electrical%20Design/docs/som-pin-usage.md): which Jetson module pins the board uses
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
