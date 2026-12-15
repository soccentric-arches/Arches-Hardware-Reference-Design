# Arches rev-A — Compliance and Safety Notes

- Product safety: IEC/EN 62368-1, SELV input ≤36 V; PS2 current limits on external
  ports (OUT_VIN 8 A fuse, +5 V GH ports 0.5 A switches, J_SMB 100 mA switch + PTC).
- EMC: EN 55032 Class A/B target, EN 61000-6-2 immunity; 8-layer stack with solid GND
  reference planes, chassis-bonded shields to FE, TVS on every external pin,
  isolation on CAN1/CAN2/SER1.
- Clamp coordination: F1 15 A -> 5.0SMDJ36CA (VR 36 V, clamp ≤70 V at 230 A 8/20) ->
  LTC4368 OV 38 V ±3 % (≤2 µs turn-off, ≤400 µF bulk -> ΔV≈0.07 V) -> 39.2 V max <
  42 V abs max of LM61495/LM5176 55 V/LMR36006 60 V.
- Machinery: ISO 13849-1 Category 3 structure (dual channel, force-guided relays,
  feedback, monitored manual reset, window watchdog); no PL/SIL claim in rev A.
- Vibration: IEC 60068-2-6 (2 g, 5–500 Hz), -2-64 random, -2-27 30 g shock;
  locking connectors, M.2 screwed, module on SO1/SO2.
- Radio: pre-certified 5G / Wi-Fi/BT / GNSS modules, external antenna bulkheads.
- Materials: RoHS 3 (EU 2015/863), REACH SVHC, WEEE, lead-free.
- Rating label: 9–36 V DC, 105 W max, DC only, IP40 ports mated/capped, 0–50 °C
  with power-mode derating, CE/UKCA/FCC SDoC marks.
