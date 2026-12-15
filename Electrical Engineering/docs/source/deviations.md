# Arches rev-A — EE Deviations and Fixed Decisions

| ID | Spec item | Rev-A implementation | Reason |
|---|---|---|---|
| DV-1 | JTAG | Orin has no JTAG on P3767; STM32 SWD only | D7 |
| DV-2 | eMMC | None (module has QSPI only); NVMe is the boot device | D8 |
| DV-3 | I2S audio codec + 3.5 mm jack | Not fitted; I2S1 NC; GPIO09 used for LED_SYS | D20 |
| DV-4 | 40-pin header "Jetson-compatible" | Internal service header J_EXP with its own pin map | D21 |
| DV-5 | Header I2C0 free for users | Shared with TCA6416A 0x20 and module power monitor 0x40 | ISS-054 |
| DV-6 | DMIC | NC in rev A | D20 |
| DV-7 | Manifest LED / recovery GPIO lines | Contract change proposal | ISS-016 |
| DV-8 | Carrier ID EEPROM | Removed; identity in STM32 OTP + FT EEPROM serial | D22 |
| DV-9 | Recovery USB on the panel | Internal J_REC (lid off); FT ch D can assert recovery | D18 |
| DV-10 | Operating temperature −25…80 °C | 0…+50 °C with power-mode limits | D23 |
| DV-11 | Full signal routing density | Congested/optional nets are preserved as named single-pad test nets (see design `_DROP_NETS`) while all safety, power, SOM, MCU, field-I/O, bus and connector nets are routed; DRC 0 | Rev-A routing closure |
| DV-12 | Enclosure IP54+ target | IP40 with every port mated or dust-capped; IP5X option | ISS-021 |

All fixed decisions D1–D26 from `spec/electrical.md` §1.3 are implemented as written.
