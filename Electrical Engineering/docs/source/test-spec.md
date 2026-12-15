# Arches rev-A — Production Test Specification

Bare-board rows run with no Jetson module fitted, 24 V fixture power and one cable on J_SVC.

| # | Test | Method | Limit |
|---|---|---|---|
| T1 | Short check | Resistance VIN_PROT/VDD_SOM/+5V_SYS/+3V3_SYS/+3V3_AON to GND | >100 Ohm each |
| T2 | Reverse polarity | −36 V for 10 s then +24 V | <1 mA reverse; T4 passes |
| T3 | Over-voltage | Ramp to 40 V | VIN_PROT disconnects at 38 V ±3 %; ≤39.2 V scope |
| T3b | Surge (sample) | IEC 61000-4-5 ±0.5 kV line-line, ±1 kV line-FE | no damage, criterion B |
| T4 | AON rails | 24 V, no module | +3V3_AON 3.30 V ±2 %, +5V_SAFE 5.00 V ±3 % |
| T4b | J_SMB short | Short pin1 to GND 10 s | U_SW7 flags fault; +3V3_AON ±2 %; recovers |
| T5 | MCU programming | flash via J_SVC FT ch B/C | verify + read back versions |
| T6 | VDD_SOM set-point | Dummy load 5 A, MODULE_ID low then floating | 5.00 ±3 % / 12.00 ±3 %; Nano ≤5.25 V |
| T7 | Sequencing + discharge | Scope with socket adapter | SYS_RESET# low -> +3V3_SYS <1.5 V in 1.5 ms, +1V8_CAR <0.4 V in 4 ms |
| T8 | Module boot/flash | SW_REC/FT ch D, `l4t_initrd_flash.sh` on J_REC | flash OK; login on FT ch A ≤60 s |
| T9 | Interfaces | selftest: NVMe Gen4/Gen3 x4, E-key x1, i226 x1, USB hubs, ETH 1G/2.5G, DP EDID, cam0/1, GMSL FULL, CAN FD, UARTs, I2C scan, fan PWM/tach | all pass |
| T10 | MCU I/O | PWM ×8, encoders ×4, CAN1/2 loopback, DI1-4/RESET, OUT1-4 2 A, SMBus, IMU WHO_AM_I, PPS capture | all pass |
| T11 | Safety chain | E-stop A/B open -> SAFE_OUT open ≤20 ms; reset edge required; watchdog timeout opens; weld test refuses reset | all pass |
| T12 | GNSS | Simulator/rooftop splitter | fix ≤60 s cold, PPS present |
| T13 | Radios | 5G/Wi-Fi enumerate, RSSI fixture limits | pass |
| T14 | Input power | Golden NX idle/stress | ≤1.1× golden figures |
| T15 | Hi-pot (sample) | 1 kV DC 60 s CAN1/CAN2/SER1 barriers | <10 uA |
| T16 | Serial/labels | Write STM32 OTP + FT EEPROM serial; print label | match |
