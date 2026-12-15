# Arches rev-A — Level-Shift and IOFF Map

| Group | Ref | Part | Signals | A side | B side | OE |
|---|---|---|---|---|---|---|
| LS1 | U_LS1 | SN74AXC4T774 | SPI0 SCK/MOSI/CS0 to STM32, MISO back | +1V8_CAR | +3V3_AON | SOM_PWR_GOOD |
| LS2 | U_LS2 | TXU0304 | UART2 TX/RX to FT ch A / J_DBG | +1V8_CAR | +3V3_SVC | SOM_PWR_GOOD |
| LS2b | U_LS3 | SN74AXC4T774 | MCU_IRQ, GNSS_PPS | +1V8_CAR | +3V3_AON | SOM_PWR_GOOD |
| LS3 | U_LS4 | SN74AXC4T774 | UART0 to TRS3221E SER2 | +1V8_CAR | +3V3_SYS | SOM_PWR_GOOD |
| LS4 | U_LS5 | SN74AXC4T774 | UART1 to isolated SER1 | +1V8_CAR | +3V3_SYS | SOM_PWR_GOOD |
| LS5 | U_LS6 | SN74AXC4T774 | SPI1 to J_EXP | +1V8_CAR | +3V3_SYS | SOM_PWR_GOOD |
| LS6 | U_LS7 | SN74AXC4T774 | I2S0 to J_EXP | +1V8_CAR | +3V3_SYS | SOM_PWR_GOOD |
| LS7 | U_LS8 | SN74AXC4T774 | GPIO02–05 M.2 W_DISABLE/RESET | +1V8_CAR | +3V3_SYS | SOM_PWR_GOOD |
| LS8 | U_LS9 | SN74AXC4T774 | SHUTDOWN_REQ#, SYS_RESET#, SPI1_CS1 | +1V8_CAR | +3V3_AON | SOM_PWR_GOOD |
| LSF | Q_FAN1/2 | DMN26D0UFB4 | FAN_PWM GPIO14 / FAN_TACH GPIO08 | +1V8_CAR | +5V_SYS | — |
| SVC | U_LSSVC1/2/3 | TXU0304/TXU0101/TXS0102 | FT ch B/C/D <-> STM32 | +3V3_SVC | +3V3_AON | always on |

All FT-to-STM32 paths are IOFF (Hi-Z when either rail is off); NRST and BOOT0 are
open-drain FET/diode-OR so an unpowered driver cannot hold them.
