# Arches — Electrical Design

Arches rev-A: Jetson Orin NX/Nano + STM32F767 robotics carrier and enclosure. This folder holds the electrical design: the KiCad project for the 8-layer 210 × 145 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Arches PCB, 3D view](images/Arches-pcb.png)

## Board

- Size: 210 × 145 mm, 8 layers, 1.6 mm thick
- Corner radius: 3.0 mm
- Max component height: 22.0 mm top, 3.0 mm bottom
- Mounting holes: 5

The design has 398 parts and 705 nets across 15 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 9-36 V DC input, TVS, reverse/OV protection, hot-swap, INA226 (42 parts) |
| 8.2 | Power_SOM | LM5176 VDD_SOM 5 V/12 V set by MODULE_ID, discharge, sequencing (29 parts) |
| 8.3 | Power_Rails | +5V_SYS, +3V3_SYS, +3V3_AON, +5V_SAFE, WWAN, PoC, +1V8_CAR (61 parts) |
| 8.4 | SOM | Jetson Orin P3767 260-pin SO-DIMM, straps, RTC, FE bonding (34 parts) |
| 8.5 | PCIe_Storage | M.2 M-key NVMe on PCIe0 x4 and AC coupling (1 part) |
| 8.6 | Wireless | M.2 E-key Wi-Fi 6/BT, M.2 B-key 5G, nano-SIM and eSIM (7 parts) |
| 8.7 | Ethernet | GbE magjack, Intel i226-IT 2.5GbE, M12 X-coded (13 parts) |
| 8.8 | USB | USB5744/USB2513B hubs, FT4232H, MCP2221A, USB-C/A, VBUS switches (40 parts) |
| 8.9 | Camera | 2x CSI FPC, GMSL2 MAX96712 quad deserializer and 4x FAKRA (FULL) (16 parts) |
| 8.10 | Safety | Dual-channel E-stop, force-guided relays K1/K2, reset K3, TPS3430 (21 parts) |
| 8.11 | Field_IO | 4x 3 A low-side outputs and 4x 24 V isolated digital inputs (25 parts) |
| 8.12 | Motion | 8 PWM outputs and 4 differential quadrature encoders (22 parts) |
| 8.13 | CAN_Serial | CAN FD, 2x isolated CAN 2.0B, isolated RS-485/232, RS-232, BMS (28 parts) |
| 8.14 | MCU | STM32F767ZIT6, crystals, SWD, BMI088, ZED-F9P, INA226/TMP1075 (34 parts) |
| 8.15 | Expansion_UI | 40-pin service header, fan, DisplayPort, buttons, LEDs, TCA6416A (25 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 293 | 378 | 36 |
| FULL | 310 | 396 | 37 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 0 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Arches.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
