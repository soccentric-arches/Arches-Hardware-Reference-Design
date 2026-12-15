# Arches rev-A — Enclosure Requirements

| ID | Requirement | Acceptance | Source | Verification |
|---|---|---|---|---|
| REQ-001 | Two-part machined 6061 aluminium tray + finned lid | parametric script model | ME §1 | generate.py |
| REQ-002 | Outer body 218 x 157 x 58 mm, 242 mm flange span | exact ±0.1 mm | ME §4 | fit-check 1 |
| REQ-003 | PCB bottom 6.0 mm above inner floor, inner lid 30 mm above PCB bottom | Z=9.0/39.0 mm | YAML enclosure_reference | fit-check 4 |
| REQ-004 | 5 PCB bosses at H1–H5, 2 side ledges, M3 tapped 7 mm | engagement >=4.5 mm | YAML mounting_holes | fit-check 4/11 |
| REQ-005 | Every YAML front/rear connector window centred/sized | ±0.1 mm, web >=1.2 mm | YAML edge_connectors | fit-check 5 |
| REQ-006 | Panel bulkheads, FAN_EXT, CSI slot on side walls | 9 items | YAML panel_items | fit-check 6 |
| REQ-007 | 12 LED light-pipe holes in fin-free label strip | 12/12, Ø3.1/Ø2.1 | YAML leds/light_pipe | fit-check 7 |
| REQ-008 | Thermal pedestals for SOM/NVMe/WWAN/DES | compression 20–40 %, bond 0.05–0.15 | ME §8 | fit-check 8 |
| REQ-009 | Zero interference with real PCB STEP | <1e-3 mm3 | ME §9 | fit-check 9 |
| REQ-010 | 14 M3 lid screws, masked FE bond strip | engagement >=4.5 mm | ME §6/§7 | fit-check 11 |
| REQ-011 | IP40 with ports mated/capped; O-rings and gaskets defined | ports mated/capped | ME §3 | labels/README |
| REQ-012 | Thermal rating 0–50 °C with power-mode derating | identical to EE D23 | ME §8 | thermal.md |
| REQ-013 | Vibration IEC 60068-2-6 / -2-64 with first mode >=150 Hz | hand calc note | ME §3 | vibration.md |
| REQ-014 | Mounting flanges 4x M5 slots, 12 mm X extension | 4 flanges | ME §7 | fit-check 1 |
| REQ-015 | Rating and legend labels 1:1 SVG/PDF | >=4 label files | ME §7.13 | drawings.py |
