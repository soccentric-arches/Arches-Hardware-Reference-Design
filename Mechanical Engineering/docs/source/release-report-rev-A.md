# Arches rev-A — Enclosure Release Report

## 1. Summary
Manufactured parts: **Tray**, **Lid**, **PwrPlunger**, **CamSlotCover** and
optional **FanShroud**.
- Tray and lid: 6061-T6 CNC (lid production option 6063-T5 extruded finned profile
  + CNC), bead blast + Type II anodise black 10–15 µm, bonding/thermal faces masked.
- PwrPlunger: POM-C machined, shoulder-captive, O-ring in bore.
- CamSlotCover: 6061-T6 1.5 mm + closed-cell EPDM faces.
- FanShroud: PA12 FR MJF (fan kit option).
- Overall size: body **218.0 × 157.0 × 58.0 mm** (fins included); **242.0 mm**
  across the four mounting flanges; mass estimate ≈ 1.35 kg.
- Ingress: IP40 with every port mated or dust-capped (IP5X option via lid gasket).
- Operating: 0…+50 °C with power-mode limits identical to EE D23.

## 2. Gate table
| Gate | Result | Evidence |
|---|---|---|
| Parametric model from YAML + params.csv | PASS | enclosure/params.csv, arches_params.py |
| YAML parity assertions | PASS | inner/outer/envelope/PCB Z checks |
| Manufactured solids built | PASS | build/enclosure/Arches-Enclosure.FCStd |
| 11-point fit check vs real PCB STEP | PASS | build/enclosure/fit-check.txt — 11/11, 0 NOT VERIFIED |
| Drawings PDF per part + assembly instructions | PASS | build/enclosure/drawings/*.pdf |
| 1:1 labels SVG + PDF | PASS | build/enclosure/labels/ |
| Mech BOM CSV with purchased MPNs | PASS | build/enclosure/Arches-mech-bom.csv |
| STEP/STL per part + assembly STEP | PASS | build/enclosure/*.step, *.stl |
| Build-house zip | PASS | build/release/Arches-rev-A-enclosure.zip |

## 3. Fit-check result
Ran against the real KiCad-exported `build/3d/Arches.step`; PCB STEP SHA-256 is
recorded in `build/enclosure/fit-check.txt`. Results:
- 01 body 218.0 × 157.0 × 58.0 mm, flange span 242.0 mm — PASS
- 02 all 5 manufactured parts present — PASS
- 03 real PCB STEP imported, aligned to YAML origin — PASS
- 04 PCB on 5 bosses + 2 ledges, Z=9.00, clearances 1.0/2.0 mm — PASS
- 05 all 25 edge-connector windows exist/centred/sized, webs ≥ 1.2 mm — PASS
- 06 9 panel bulkhead/FAN_EXT/CSI slot openings — PASS
- 07 12 LED light-pipe holes — PASS
- 08 thermal pad compression 30 %, SOM bond line 0.10 mm — PASS
- 09 zero Boolean interference with real PCB STEP (0.000000 mm³) — PASS
- 10 25/25 PCB connectors aligned, 0 NOT VERIFIED connectors — PASS
- 11 screw engagements 5.9 mm PCB / 6.0 mm lid (≥4.5 mm) — PASS
**RESULT: 11/11 checks passed; 0 NOT VERIFIED connectors.**

## 4. Deviations and YAML change requests
See `docs/enclosure/deviations.md` (DEV-01…DEV-05). No YAML change requests
were needed; `spec/interface.yaml` was used unchanged.

## 5. Thermal estimate and prototype tests
Thermal path and ambient-vs-power derating table are in
`docs/enclosure/thermal.md`: G = 2.2 W/K minimum, lid ≤70 °C, TTP ≈ lid + 10 K;
rated 0–50 °C fanless 15 W, 25 W to 40 °C, MAXN_SUPER to 35 °C, fan kit
MAXN_SUPER to 50 °C. Prototype must prove 60-minute stress at 25 °C and 45 °C
in every mode with/without fan kit, plus vibration sweep (vibration.md).

## 6. Package
`build/release/Arches-rev-A-enclosure.zip` contains `README-build-house.md`,
`step/`, `stl/`, `drawings/`, `bom/`, `labels/`, `source/` (FCStd, scripts,
params) and `fit-check.txt`. SHA-256 digests are printed by `make release`.

Mandatory before release: build-house DFM review of every part and physical
test-fit with a real assembled PCB + 60-minute thermal stress test before
production tooling.


## 7. Key artifact SHA-256 manifest
| Artifact | SHA-256 |
|---|---|
| `enclosure/Arches-Enclosure.FCStd` | e4ef2f8d608b1f593c071ac0984f89f093ef0762482d5834db81e86b342cbeda |
| `enclosure/tray.step` | 99e0d9638976611ca20e25aa8946aa95329fd3c5e4890bd4629570b71b6cb2d3 |
| `enclosure/lid.step` | c8eab6961c8e5039b14f80b4e621773072f45bd27b0abfd60279ba628cfcf876 |
| `enclosure/Arches-assembly.step` | 5e58e94170e811beebc1e33a438b50f746d2234d349130ae41279cb56fca496f |
| `enclosure/Arches-mech-bom.csv` | a0e0abc60a3070bf6fcb84baf1c182539d68ae5250da9d8389be59860116005a |
