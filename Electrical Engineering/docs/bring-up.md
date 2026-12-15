# Arches rev-A — Bring-Up Procedure

1. Visual inspection for shorts; measure resistance VIN_PROT, VDD_SOM, +5V_SYS,
   +3V3_SYS, +3V3_AON, +5V_SAFE to GND (>100 Ohm).
2. Apply 24 V DC current-limited (0.5 A) to J_PWR pin1/2, GND pin4/5.
   Check +3V3_AON = 3.30 V ±2 %, +5V_SAFE = 5.00 V ±3 %.
3. Connect USB-C cable to J_SVC (board may be unpowered): FT4232H enumerates;
   ch A Orin UART2 console, ch C STM32 USART1 console, ch B SWD, ch D control.
4. Flash STM32 via J_TC (Tag-Connect) or FT ch B; verify bootloader + app.
5. Insert production Orin module on SO1/SO2, fit NVMe, apply 24 V; verify
   VDD_SOM = 5.0 V (Nano) or 12.0 V (NX) by MODULE_ID; verify rail sequence and
   power-rail discharge (T7).
6. Flash module over J_REC (internal USB-C direct to USB0) using
   `l4t_initrd_flash.sh`; boot Linux and login on FT ch A within 60 s.
7. Run `selftest` for PCIe/USB/ETH/DP/CSI/CAN/I2C; record results in test log.
