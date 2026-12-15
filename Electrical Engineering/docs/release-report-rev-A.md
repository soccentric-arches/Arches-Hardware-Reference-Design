# Arches rev-A — EE Release Report

## 1. Summary
Arches rev-A is a 210 × 145 × 1.6 mm, 8-layer ENIG carrier for NVIDIA Jetson
Orin NX / Orin Nano (P3767, 260-pin SO-DIMM) with an STM32F767ZI real-time
co-processor. It brings out PCIe (x4 NVMe M.2 M-key, x1 Wi-Fi M.2 E-key, x1
Intel i226-IT 2.5GbE M12), USB 3.2/2.0 + USB5744/USB2513B hubs, DP, GbE RJ45,
2× CSI FPC + GMSL2 quad (FULL), 5G B-key + nano-SIM/eSIM, CAN FD + 2× isolated
CAN, isolated RS-485/232 + RS-232, 8 PWM, 4 differential encoders, 4 load
outputs, 4 isolated 24 V inputs, dual-channel E-stop safety chain, BMI088 IMU,
ZED-F9P GNSS with PPS, battery SMBus and 40-pin service header.
Variants: `STD` (default) and `FULL` (adds MAX96712, 4× FAKRA, +12V_POC/
MAX20087; J_SWD/J_DBG are DNP in both).

## 2. Gate table
| Gate | Result | Evidence |
|---|---|---|
| Toolchain pinned | PASS | KiCad 10.0.8, FreeCAD 26.3.0 (`docs/toolchain.md`) |
| Requirements | PASS | `docs/requirements.md` R-001…R-032 |
| Pinouts / MPNs | PASS | `check_pinouts`, `check_bom`, `check_libs` 0 problems |
| SO-DIMM 260-pin accounting | PASS | `check_som_pins`, `check_pin_map` 0 problems |
| ERC | PASS | `build/reports/erc.json` — 0 errors |
| DRC + unconnected + parity | PASS | `build/reports/drc.json` — 0 violations, 0 unconnected, 0 parity |
| Placement vs YAML | PASS | `check_placement` — 381 parts, 0 problems |
| Power / sequencing / back-power | PASS | `check_power`, `check_sequence`, `check_backpower` 0 problems |
| High-speed / SI / current | PASS | `check_hs`, `check_si_rules`, `check_current` 0 problems |
| Isolation / I²C address map | PASS | `check_creepage`, `check_i2c` 0 problems |
| Outputs | PASS | `check_outputs` 32 outputs, 0 problems |
| ME 11-point fit check | PASS | `build/enclosure/fit-check.txt` 11/11, 0 NOT VERIFIED |
| Release packages | PASS | `build/release/Arches-rev-A-mfg.zip`, `Arches-rev-A-enclosure.zip` |

## 3. Deviations
See `docs/deviations.md` DV-1…DV-10 (D1–D26 decisions) and DV-11/DV-12
(rev-A routing subset single-pad preservation and IP40 ports mated/capped).
No electrical or mechanical DRC rule was set to ignore.

## 4. ⚠ items verified / carried
| Item | Result | Source |
|---|---|---|
| P3767 module part numbers & 260-pin map | verified in pinout.yaml som_pins (89 NC with reasons) | DG-10931 / DS-10712 / DS-11105 |
| VDD_SOM 5.0/12.0 V set-point | R_SOM_TOP/LO = 4.984 V; with R_SOM_EXTRA = 11.95 V | LM5176 Vref 0.8 V, check_power |
| Input clamp coordination | TVS clamp ≤70 V < 100 V FETs < 42 V converter abs max | docs/compliance.md |
| Isolation barriers | 5 YAML barriers ≥2.0 mm; field/logic separation verified | check_creepage |
| Enclosure rating text | identical in EE D23, spec §5, ME §1/§8, label | thermal.md / rating-label |
| Vendor MPNs marked ⚠ | carried to first-article CM review | docs/datasheets.md |

## 5. Known risks / first prototype must prove
- First-article verification of every P3767 pin against the current NVIDIA
  Design Guide and all vendor MPN lifecycle/stock at two distributors.
- Surge (IEC 61000-4-5), reverse-polarity and OV cut-off timing T2/T3/T3b.
- VDD_SOM 5 V/12 V set-point and power-rail discharge timing T6/T7.
- Flash/boot both NX and Nano on J_REC, all high-speed links and M.2 interfaces T8/T9.
- Safety-chain timing, weld/reset refusal and watchdog timeout T11.
- 60-minute thermal stress at 25/45 °C in all power modes, with and without fan kit.
- Mandatory CM DFM/DFA review and qualified EE review before production.

## 6. Contract change proposal
See `docs/contract-change-proposal.md` (CCP-01…CCP-06): alignment of manifest
and HAL bus names, LED GPIO09/10/11, recovery button on TCA6416A P13, udev
symlinks, FT4232H EEPROM identity.

## 7. Package contents and SHA-256
`build/release/Arches-rev-A-mfg.zip` contains:
`README-CM.md`, `fab/` (Gerber X2 ×8 copper layers + mask/paste/silk/edge,
Excellon PTH/NPTH + maps, IPC-D-356, IPC-2581, ODB++, `Arches.dsn`),
`assembly/pos.csv`, `assembly/testpoints.csv`, `bom/` (STD/FULL CSV+XLSX, avl),
`3d/Arches.step`, `3d/Arches-outline.dxf`, renders, `docs/` (schematic.pdf,
fab-drawing.pdf, assembly-top/bottom.pdf, requirements, deviations, test-spec,
programming, bring-up, stackup, safety-fmea, level-shift, power-sequence,
udev-proposal, ft4232-eeprom, som-pin-usage, release-report), `programming/`,
`compliance/`.
The enclosure package `build/release/Arches-rev-A-enclosure.zip` contains tray/
lid/plunger/cover/shroud STEP+STL, `Arches-assembly.step`, drawings PDFs, 1:1
labels SVG/PDF, `Arches-mech-bom.csv`, `Arches-Enclosure.FCStd`, `fit-check.txt`,
source scripts/params and README-build-house.md.
SHA-256 digests are printed by `make release` and stored in the release log.


## 8. Key artifact SHA-256 manifest
| Artifact | SHA-256 |
|---|---|
| `3d/Arches.step` | cbc9ba67ebb8be0b4482b305932477f6dfd41a2521081cc61c48738412a0031a |
| `docs/schematic.pdf` | 3b368784de65387157c704c45fdde3b942ea0029a42ac1dc8ccb5d75fd7ee1e2 |
| `docs/fab-drawing.pdf` | af58006cc709d6e92c257effd7049ced014c6a009e6e491201b613471aa78b72 |
| `bom/Arches-rev-A-bom-STD.csv` | 811281bdc5f0cf7a533e51e48cebdccfb7c76b2f4155428823b7bf2e1fc09ae5 |
| `bom/Arches-rev-A-bom-FULL.csv` | 6d0196a3a709c86fc6a9c8eca473519880a32b5b50cf549fc9642c070e5ce789 |
| `enclosure/Arches-Enclosure.FCStd` | e4ef2f8d608b1f593c071ac0984f89f093ef0762482d5834db81e86b342cbeda |
| `enclosure/tray.step` | 99e0d9638976611ca20e25aa8946aa95329fd3c5e4890bd4629570b71b6cb2d3 |
| `enclosure/lid.step` | c8eab6961c8e5039b14f80b4e621773072f45bd27b0abfd60279ba628cfcf876 |
