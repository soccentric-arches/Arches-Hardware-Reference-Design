# Arches rev-A — Org Contract Change Proposal

| ID | Contract | Current | Proposed | Reason |
|---|---|---|---|---|
| CCP-01 | `arches.json` / `platform_arches.h` | manifest `spidev0.0`, `ttyTHS0/1`, `gpiochip1/2`; HAL `spidev1.0/1.1`, `ttyTHS1/2`, `gpiochip0` | bind SPI0/1, UART0/1/2 and GPIO expander lines as documented in `spec/electrical.md` §1.4/§7 | known inconsistency; hardware brings out both SPI controllers and all three UARTs |
| CCP-02 | board manifest LEDs | gpiochip1 lines 7/8/9 | GPIO09/10/11 for LED_SYS/OS/HW | GPIO07/08 needed for MCU_IRQ and fan tach |
| CCP-03 | recovery button | gpiochip1 line 3 | TCA6416A P13 = gpiochip2 line 11 | line 3 unavailable; documented in §7.2/§7.6 |
| CCP-04 | GPIO expander | gpiochip2 line 5 = CAN0_TERM | verified: TCA6416A P05 | manifest contract preserved |
| CCP-05 | udev | `/dev/ttyACM0` mcu-stm32 | MCP2221A 04D8:00DD symlink `mcu-stm32`; ZED-F9P `gnss0` | see udev-proposal.md |
| CCP-06 | FT4232H EEPROM | none | program channel A/I2C serial and channel B MPSSE SWD | see ft4232-eeprom.md |
