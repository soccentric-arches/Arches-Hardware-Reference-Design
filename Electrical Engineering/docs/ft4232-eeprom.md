# Arches rev-A — FT4232H EEPROM Configuration

U_FTEEP is a 93LC56B on the FT4232H Microwire EEPROM pins. Programming data:

| Setting | Value |
|---|---|
| Manufacturer | "SoCcentric" |
| Product | "Arches rev-A Service" |
| Serial | per-board 8-character serial (also written to STM32 OTP) |
| Self-powered | 0 (bus-powered from J_SVC VBUS) |
| Max power | 100 mA |
| Channel A | UART (Orin UART2 console) |
| Channel B | MPSSE (STM32 SWDIO/SWCLK) |
| Channel C | UART (STM32 USART1 console/bootloader) |
| Channel D | GPIO/bit-bang (FORCE_RECOVERY, NRST, BOOT0) |
