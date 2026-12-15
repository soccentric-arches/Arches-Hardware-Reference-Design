# Arches rev-A — EE Requirements

| ID | Domain | Requirement | Limit / Acceptance | Source | Verification |
|---|---|---|---|---|---|
| R-001 | Product | Jetson Orin NX/Nano carrier board with STM32F767ZI co-processor | 210 x 145 x 1.6 mm, 8 layers | spec §1 / EE D1 | check_placement |
| R-002 | Product | Production P3767 modules only (NX 16/8 GB, Nano 8/4 GB) | 260-pin SO-DIMM TE 2309413-1 | EE §1.3 D2 | check_som_pins |
| R-003 | Baseline | Orin debug/recovery | UART2 console via FT4232H + internal J_REC direct USB0 | EE §4 D7/D10 | check_backpower |
| R-004 | Baseline | STM32 SWD + Tag-Connect | J_SWD (DNP) + J_TC TC2030 + FT4232H ch B | EE D7 | check_bom |
| R-005 | Baseline | NVMe SSD | M.2 M-key 2280 on PCIe0 x4 | EE D9 | check_pin_map |
| R-006 | Baseline | No eMMC on P3767; QSPI + NVMe boot | deviation DV-2 | EE D8 | deviations.md |
| R-007 | Power | Wide input 9–36 V DC, reverse polarity, OV cut-off 38 V, hot-swap 14 A | 100 V-class chain, 15 A fuse | EE D3/D19 | check_power, check_current |
| R-008 | Power | VDD_SOM 5.0 V Nano / 12.0 V NX set by MODULE_ID | 4-switch buck-boost LM5176 | EE D2/§6.5 | check_power |
| R-009 | Power | Rails +5V_SYS, +3V3_SYS, +3V3_AON, +5V_SAFE, +3V7_WWAN, +1V8_CAR, +12V_POC | ±2 % feedback dividers | EE §6.1 | check_power |
| R-010 | Power | Power-rail discharge on SYS_RESET# fall | +3V3_SYS <=1.5 ms, +1V8_CAR <=4 ms | EE D17 | check_sequence |
| R-011 | Sequencing | IGN/power button -> STM32 -> VDD_SOM -> POWER_EN -> SOM_PWR_GOOD -> rails | no back-power | EE §6.3 | check_sequence, check_backpower |
| R-012 | SOM | PCIe0 x4 NVMe, PCIe1 x1 E-key, PCIe2 x1 i226; PCIe3 test pads | per-signal map | EE D9/§7.1 | check_pin_map |
| R-013 | SOM | USB0 direct J_REC; USBSS0+USB1 to USB-A; USBSS1+USB2 to USB5744 hub | no hub in recovery path | EE D10 | check_pin_map |
| R-014 | SOM | DisplayPort DP1 only, no passive DP++ | DP receptacle J_DP | EE D12 | check_bom |
| R-015 | SOM | GbE RJ45 + 2.5GbE i226-IT on M12 X-coded | 1000BASE-T / 2.5GBASE-T | EE §7.1/8.7 | check_bom |
| R-016 | Camera | CSI2/CSI3 to 2x 22-pin FPC (cam0/cam1); GMSL2 quad MAX96712 FULL | 4x FAKRA, PoC | EE D11/§8.9 | check_bom |
| R-017 | Wireless | M.2 E-key Wi-Fi/BT, M.2 B-key 5G, nano-SIM + eSIM (FULL) | USB3/USB2/SIM | EE D9/§8.6 | check_bom |
| R-018 | STM32 | USART3 PD8/PD9 115200 via MCP2221A to /dev/ttyACM0 | fixed firmware contract | EE D4 | check_pin_map |
| R-019 | STM32 | 8 MHz HSE crystal, dual-bank A/B bootloader, SWD | 216 MHz PLL | EE D5 | check_bom |
| R-020 | STM32 | SPI1 slave link on Orin SPI0 CS0 + MCU_IRQ | 25 MHz design | EE D6 | check_pin_map |
| R-021 | STM32 | 8 PWM outputs TIM1/TIM8, 4 differential encoders | 0–5 V selectable, RS-422 | EE §7.4/8.12 | check_bom |
| R-022 | STM32 | 2x isolated CAN 2.0B, SW termination; 1x Orin CAN FD | ISOW1044, TCAN1044 | EE §8.13 | check_creepage |
| R-023 | STM32 | BMI088 IMU on SPI2; ZED-F9P GNSS on USB + PPS | PPS to Orin + STM32 | EE §7.4/8.14 | check_bom |
| R-024 | Safety | Dual-channel force-guided E-stop, seal-in, monitored reset, window watchdog | ISO 13849 Cat 3 structure, no PL claim | EE D13/§8.10 | check_bom |
| R-025 | Field I/O | 4x 3 A low-side outputs, 4x 24 V isolated inputs | BTF3050, ISO1212 | EE §8.11 | check_bom |
| R-026 | Serial | Isolated RS-485/RS-232 SER1, RS-232 SER2, BMS SMBus | barriers per YAML | EE §8.13 | check_creepage |
| R-027 | Protection | ESD on all external ports; current-limited switches on exported 5 V/3V3 pins | IEC 61000-4-2 | EE §6.4 | check_bom |
| R-028 | Mechanics | Board 210 x 145 mm, 4 mm side keep-out, 5 FE mounting holes | YAML schema 2 | EE §10 | check_placement |
| R-029 | Enclosure | 218 x 157 x 58 mm body, 242 mm flange span, IP40 | ME §1/§4 | fit-check 1–11 |
| R-030 | Thermal | 0–50 °C fanless 15 W; 25 W to 40 °C; MAXN_SUPER to 35 °C; fan kit to 50 °C | G=2.2 W/K | thermal.md |
| R-031 | Compliance | CE/UKCA/FCC SDoC, EN 62368-1, IEC 60068-2-6 | RoHS 3, REACH | compliance.md |
| R-032 | Test | T1–T16 production test and bring-up documented | fixture automated | test-spec.md |
