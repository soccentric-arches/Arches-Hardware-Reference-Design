# Arches rev-A — Stackup and Impedance

8 layers, 1.6 mm ±10 %, high-Tg FR-4 (Df ≤0.010 @10 GHz, Isola 370HR / Panasonic R-1755V
class), ENIG, matte black mask both sides, white silkscreen.

| Layer | Use | Nominal Cu / dielectric |
|---|---|---|
| L1 F.Cu | component / short HS breakout | 0.5 oz + plating 0.045 mm |
| PP 1-2 | prepreg | 0.100 mm |
| L2 In1.Cu | GND solid reference plane | 1 oz 0.035 mm |
| core 2-3 | core | 0.150 mm |
| L3 In2.Cu | signal / stripline | 0.5 oz 0.018 mm |
| PP 3-4 | prepreg | 0.150 mm |
| L4 In3.Cu | signal / stripline | 0.5 oz 0.018 mm |
| core 4-5 | core | 0.534 mm |
| L5 In4.Cu | signal / stripline | 0.5 oz 0.018 mm |
| PP 5-6 | prepreg | 0.150 mm |
| L6 In5.Cu | power plane (+3V3_SYS) | 1 oz 0.035 mm |
| core 6-7 | core | 0.150 mm |
| L7 In6.Cu | power plane (+5V_SYS) | 1 oz 0.035 mm |
| PP 7-8 | prepreg | 0.100 mm |
| L8 B.Cu | signals / bottom | 0.5 oz + plating 0.045 mm |

Impedance classes: PCIE_G4 85 Ω diff, PCIE_CLK 85–100 Ω diff, USB3_90 90 Ω diff,
USB2_90 90 Ω diff, DP_100/CSI_100 100 Ω diff, ETH_100 100 Ω diff, GMSL_50 50 Ω SE.
FAB owns final impedance solve; ±10 % with coupons required. Minimum trace/space
0.09 mm (module breakout only), via 0.2/0.45 mm through vias, copper-to-edge
0.5 mm outer / 1.0 mm planes (YAML edge_rules), FE ledge pads exception.
