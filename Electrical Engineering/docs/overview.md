# Arches rev-A

Product: Arches  
Revision: A

## Board

- Size: 210.0 x 145.0 mm, 8 layers, 1.6 mm
- Corner radius: 3.0 mm
- Max component height: 22.0 mm top, 3.0 mm bottom
- Mounting holes: 5
- Edge connectors: 25
- LEDs: 12

## Design

- Parts: 398 (ALL, DNP, FULL variants)
- Nets: 705

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 9-36 V DC input, TVS, reverse/OV protection, hot-swap, INA226 (42 parts) |
| 8.2 | Power_SOM | LM5176 VDD_SOM 5 V/12 V set by MODULE_ID, discharge, sequencing (29 parts) |
| 8.3 | Power_Rails | +5V_SYS, +3V3_SYS, +3V3_AON, +5V_SAFE, WWAN, PoC, +1V8_CAR (61 parts) |
| 8.4 | SOM | Jetson Orin P3767 260-pin SO-DIMM, straps, RTC, FE bonding (34 parts) |
| 8.5 | PCIe_Storage | M.2 M-key NVMe on PCIe0 x4 and AC coupling (1 parts) |
| 8.6 | Wireless | M.2 E-key Wi-Fi 6/BT, M.2 B-key 5G, nano-SIM and eSIM (7 parts) |
| 8.7 | Ethernet | GbE magjack, Intel i226-IT 2.5GbE, M12 X-coded (13 parts) |
| 8.8 | USB | USB5744/USB2513B hubs, FT4232H, MCP2221A, USB-C/A, VBUS switches (40 parts) |
| 8.9 | Camera | 2x CSI FPC, GMSL2 MAX96712 quad deserializer and 4x FAKRA (FULL) (16 parts) |
| 8.10 | Safety | Dual-channel E-stop, force-guided relays K1/K2, reset K3, TPS3430 (21 parts) |
| 8.11 | Field_IO | 4x 3 A low-side outputs and 4x 24 V isolated digital inputs (25 parts) |
| 8.12 | Motion | 8 PWM outputs and 4 differential quadrature encoders (22 parts) |
| 8.13 | CAN_Serial | CAN FD, 2x isolated CAN 2.0B, isolated RS-485/232, RS-232, BMS (28 parts) |
| 8.14 | MCU | STM32F767ZIT6, crystals, SWD, BMI088, ZED-F9P, INA226/TMP1075 (34 parts) |
| 8.15 | Expansion_UI | 40-pin service header, fan, DisplayPort, buttons, LEDs, TCA6416A (25 parts) |
