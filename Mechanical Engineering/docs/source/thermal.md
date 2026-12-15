# Arches rev-A — Thermal Design

## Heat sources (from YAML `heat_sources`, `power`)

| Source | Typical W | Max W | Interface |
|---|---|---|---|
| Jetson Orin NX/Nano TTP | 15 | 40 | PTM7950 0.25 mm -> lid pedestal |
| NVMe SSD | 3 | 8 | 1.5 mm gap pad, 30 % compression |
| 5G M.2 module | 2.5 | 7 | 2.0 mm gap pad, 30 % compression |
| Wi-Fi / i226 / DES / VDDSOM / misc | 8.5 | 19.5 | lid/tray conduction + convection |
| **Internal dissipation** | **~28 W** | **74.5 W** | YAML power.internal_dissipation_max |

## Conduction path
TTP -> PTM7950 0.25 mm (bond line 0.10 mm, ~0.2 K/W) -> 6061 lid pedestal
-> 4 mm lid plate spreading -> 29 fins (2 x 15 mm, 7 mm pitch, ~0.15 m² wetted)
-> natural convection + radiation; secondary path through 14 M3 screws and the
masked 4 mm bond strip into tray walls (~0.10 m²).

## External conductance
Natural convection h = 6–8 W/m²K, fin efficiency 0.85, emissivity 0.85:
G ≈ 2.2–2.8 W/K. Design uses conservative **G = 2.2 W/K** and lid limit 70 °C
(TTP ≈ lid + 10 K). Allowed internal dissipation = 2.2 × (70 − T_amb):

| Ambient | Allowed internal W | Mode | Status |
|---|---|---|---|
| 50 °C | 44 W | 15 W module (≈44 W) | Rated max fanless |
| 40 °C | 66 W | 25 W module (≈56.5 W) | Rated |
| 35 °C | 77 W | MAXN_SUPER (≈74.5 W) | Rated |
| 50 °C with fan kit (G ≥ 3.7 W/K) | 74.5 W | MAXN_SUPER | Rated with fan kit |

Rating text (identical in EE D23, spec §5, ME §1/§8, label and datasheet):
**0…+50 °C fanless with module in 15 W mode; 25 W mode to +40 °C; MAXN_SUPER to
+35 °C; fan kit: MAXN_SUPER to +50 °C.**

## Prototype verification
Thermocouples on TTP edge, pedestal, lid centre, fin tip; `tegrastats` logging;
60 min CPU+GPU+NVMe stress at 25 °C and 45 °C in each power mode, with and without
fan kit; pass if lid ≤70 °C, TTP ≤80 °C, ΔT within ±25 % of estimate.
