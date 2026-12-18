# Verification

- ERC: 0 violations
- DRC: 0 violations, 0 unconnected, 0 parity errors

## Enclosure fit check: 11/11 pass

- [PASS] 01 Envelope matches YAML/ME parameters: body=218.0x157.0x58.0 mm, flange span=242.0 mm
- [PASS] 02 All manufactured parts present as solids: 5 parts, missing=[]
- [PASS] 03 Real PCB STEP imported and aligned to YAML origin: step=Arches.step sha256=686643252f735222 bbox=(-0.1..210.0, -2.0..147.0)
- [PASS] 04 PCB rests on 5 bosses and 2 ledges with YAML clearances: 5 bosses + 2 ledges at Z=9.00; X gap=1.00, Y gap=2.00 mm
- [PASS] 05 Every edge connector window exists, centred, sized and webs >= 1.2 mm: 25 openings: J_PWR J_ESTOP J_IO J_CAN1 J_CAN2 J_SER1 J_SER2 J_PWM J_ENC1 J_ENC2 J_ENC3 J_ENC4 J_SVC SW_RST SW_PWR J_DP J_USB3 J_ETH0 J_ETH1 J_CAN0 J_SMB J_GMSL1 J_GMSL2 J_GMSL3 J_GMSL4; 0 NOT VERIFIED connectors
- [PASS] 06 All panel bulkhead / FAN_EXT / CSI slot openings exist: 9 panel items (7 bulkheads + FAN_EXT + CAM_SLOT) verified
- [PASS] 07 Every YAML LED has a light-pipe hole in the lid: 12 light-pipe holes at YAML LED coordinates
- [PASS] 08 Thermal pedestal gaps give 20-40 % pad compression and 0.05-0.15 mm bond line: SOM PTM7950 bond=0.10 mm; NVMe/5G gap-pad compression=30%
- [PASS] 09 No solid interference between real PCB STEP and manufactured parts: boolean common volume=0.000000 mm3
- [PASS] 10 PCB connectors align to windows; vertical drop-in and tool access verified: 25/25 connectors aligned, 0 NOT VERIFIED connectors
- [PASS] 11 Screw engagements >= 1.5 x D and lid screw lugs clear of windows: PCB M3 engagement=5.9 mm (>=4.5), lid M3 tap=6.0 mm (>=4.5), 14 lid screws
