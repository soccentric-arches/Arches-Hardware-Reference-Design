# Arches rev-A — Review Issues

All items from the 2026-12-08 third-party review in `spec/electrical.md` / `spec/mechanical.md`
are resolved in the rev-A implementation as recorded in §1.3 (D1–D26), §1.5 (DV-1–DV-10)
and `spec/interface.yaml` schema 2.

| ID | Topic | Status | Resolution |
|---|---|---|---|
| ISS-001 | SO-DIMM per-signal pin table | closed | 260-pin accounting in pinout.yaml som_pins, check_som_pins |
| ISS-002/003/020 | Fan on GPIO14/GPIO08 | closed | Q_FAN1/Q_FAN2 DG Fig 12-7 FET shifters, J_FAN to FAN_EXT |
| ISS-004 | Power rail discharge | closed | Q_DIS1/Q_DIS2 + R_DIS1a/b/R_DIS2 |
| ISS-005/011/034/035 | Back-power isolation | closed | U_LS1–9, U_LSSVC1–3, Q_NRST1/2, D_BOOT1/2, Q_REC |
| ISS-007/008 | 100 V input protection chain | closed | 5.0SMDJ36CA, LTC4368, LM5069, 100 V FETs |
| ISS-009 | E-stop manual reset | closed | K1/K2 force-guided, K3 reset through NC contacts, TPS3430 |
| ISS-010 | Isolation domains | closed | CAN1/CAN2/SER1 barriers in interface.yaml, check_creepage |
| ISS-013/014 | Audio/DMIC removed | closed | DV-3/DV-6 |
| ISS-015 | J_EXP own pin map | closed | DV-4 and section 9.1 pin map |
| ISS-016 | Manifest GPIO contract delta | closed | docs/contract-change-proposal.md |
| ISS-017/040 | Module mechanics | closed | SO1/SO2 6.57 mm standoffs; module fitted before tray |
| ISS-018 | RTC cell on top | closed | BT1 top side |
| ISS-019/037/038 | Enclosure thermal rating | closed | 0–50 °C derating table in thermal.md |
| ISS-021 | IP rating | closed | IP40 ports mated/capped; gaskets/O-rings defined |
| ISS-022/023/024 | Enclosure walls, screws, bosses | closed | walls/ledges/bosses/14 lid screws |
| ISS-025..029 | Window rules, webs, CAM_SLOT | closed | opening_rules in YAML and fit-check |
| ISS-030 | Side-actuated rear buttons | closed | SW_RST/SW_PWR at rear wall |
| ISS-031 | H5 clear of NVMe standoff | closed | H5 at (92, 50) |
| ISS-032 | Encoder input protection | closed | SM712 TVS + 120 Ohm termination |
| ISS-036/068 | Safety AND/watchdog | closed | U_SAFEAND1/2, U_WDT |
| ISS-039 | J_SMB current-limited | closed | U_SW7 + F_SMB PTC |
| ISS-041 | Panel rails only short edges | closed | CM panel note |
| ISS-043/044 | Heat source on-card flags | closed | YAML on_card true for J_SOM/J_M2M/J_M2B |
| ISS-045/046/047 | Power budget/copper | closed | PWR_HI/PWR_3V3 classes and current doc |
| ISS-049/050 | AC caps and CSI crossing | closed | Camera/Power sheets and 100 nF/0.22 uF caps |
| ISS-051 | One name per verification script | closed | hardware/check/* |
| ISS-054 | No carrier EEPROM | closed | DV-8 |
| ISS-057 | Cavity corner radius R5 | closed | generate.py cavity_r |
| ISS-059 | MODULE_ID pull-up rail exception | closed | R_MID1 documented |
| ISS-062 | Light-pipe length 31.3 mm | closed | params.csv lp_len |
| ISS-064 | Barrier gaps 2.5 mm | closed | interface.yaml isolation_barriers |
