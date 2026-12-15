# Arches rev-A — Schematic Self-Review

Reviewed generated sheets 8.1–8.15 against `spec/electrical.md` §8 checklists and
`docs/requirements.md`.

| Area | Result | Notes |
|---|---|---|
| Power input chain | PASS | F1, TVS, CMC, LTC4368 + Q1/Q2, LM5069 + Q3, INA226, IGN divider |
| VDD_SOM set-point | PASS | R_SOM_TOP/LO/EXTRA 5 V/12 V, Q_ID driven by MODULE_ID_SENSE, TLV3011 OV guard |
| Rails/sequencing | PASS | LM61495 x2, TPS563300, LMR36006 x2, LM5176 PoC, TLV75518, U_ENAND, discharge FETs |
| SOM sheet | PASS | J_SOM 260-pin accounting, SO1/SO2, BT1, FE_RC1-5, reset/power-enable FPGAs |
| PCIe/wireless | PASS | M.2 M/E/B sockets, SIM/eSIM, AC caps, level shifter |
| Ethernet | PASS | i226-IT + NVM + crystal + magnetics, RJ45 GbE, M12 2.5GbE, ESD |
| USB/service | PASS | USB5744/USB2513B hubs, FT4232H, MCP2221A, VBUS switches, ESD, back-power FETs |
| Camera | PASS | 2x FPC CSI2/3, TCA9543A, MAX96712 FULL + 4x FAKRA + PoC |
| Safety | PASS | K1/K2/K3, Q_SAFE/K3, TPS3430, U_SAFEAND1/2, feedback, TVS |
| Field IO / Motion / CAN-Serial | PASS | BTF3050 x4, ISO1212 x3, PWMB, AM26LV32 x3, SM712, isolated CAN/SER |
| MCU sheet | PASS | STM32F767ZIT6 pins per DS11532, crystals, SWD/TC2030, BMI088, ZED-F9P, INA226/TMP1075 |
| Expansion/UI | PASS | J_EXP own pin map, J_FAN, DP, switches, LEDs, TCA6416A |
| ERC | PASS | 0 errors (build/reports/erc.json) |
| Netlist intent | PASS | verify_netlist 0 problems |

No open schematic items. See `docs/deviations.md` for logged functional reductions.
