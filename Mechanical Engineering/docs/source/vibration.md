# Arches rev-A — Vibration Note

- Requirements: IEC 60068-2-6 (2 g, 5–500 Hz), IEC 60068-2-64 (1.9 g rms),
  IEC 60068-2-27 (30 g, 11 ms half-sine).
- Board support: 5 M3 FE bosses (H1–H5) + 2 side ledges on 3 mm wide support
  strips under the 4 mm X keep-out; M2.5 module standoffs SO1/SO2 at 6.57 mm;
  M.2 cards screwed; BT1 retained by holder spring + RTV dot; inductors >3 g
  corner-bonded with UL 94 V-0 adhesive; locking connectors only.
- First-mode hand estimate: PCB 210 × 145 × 1.6 mm FR-4 with 381 parts, fixed on
  5 perimeter/interior bosses + 2 side ledges; equivalent plate stiffness gives
  f1 ≈ 190 Hz (simply-supported 145 mm span ~220 Hz, clamped edges higher,
  added module mass lowers to ~190 Hz), above the >=150 Hz target.
- Lid fastened by 14 M3 × 8 ISO 14581 A2 screws with Loctite 243 at 0.9 N·m;
  PCB screws M3 × 8 at 0.6 N·m with serrated washers.
- Prototype test: sine sweep 5–500 Hz at 2 g and random 1.9 g rms on a shaker
  with accelerometers on tray floor, lid and PCB centre; no fastener loosening
  and no connector discontinuity.
