# Arches rev-A — Verified Components and Datasheet Sources

| Ref | Part / MPN | Manufacturer | Source / notes |
|---|---|---|---|
| J_SOM | TE 2309413-1 | TE Connectivity | NVIDIA DG-10931 supported SO-DIMM list |
| U_PROT1 | LTC4368IDD-1 | Analog Devices | datasheet, 100 V reverse/OV protection |
| Q1,Q2,Q3 | BSC035N10NS5 | Infineon | 100 V OptiMOS, 3.5 mOhm |
| U_PROT2 | LM5069MM-2/NOPB | Texas Instruments | 80 V hot-swap controller |
| D_TVS1 | 5.0SMDJ36CA | Littelfuse | bidirectional 36 V standoff TVS |
| F1 | 0456015.ER | Littelfuse | 15 A Nano2 fuse |
| U_BB1,U_POC | LM5176PWPR | Texas Instruments | 55 V 4-switch buck-boost controller |
| U_5V,U_3V3 | LM61495RPHR | Texas Instruments | 42 V 10 A synchronous buck |
| U_AON,U_SAFE | LMR36006FSCQRNXRQ1 | Texas Instruments | 60 V 0.6 A buck |
| U_WWAN | TPS563300 | Texas Instruments | 3 A buck, SOT-583 |
| U_FT | FT4232HQ-REEL | FTDI | quad USB-UART/MPSSE, QFN-64 |
| U_HUB | USB5744-I/2G | Microchip | USB 3.2 Gen2 4-port hub |
| U_HUB2 | USB2513BI/M2 | Microchip | USB 2.0 3-port hub |
| U_MCP | MCP2221A-I/ML | Microchip | USB CDC-ACM + GPIO |
| U_ETH1 | I226-IT | Intel | 2.5GbE controller, PCIe x1 |
| U_MCU | STM32F767ZIT6 | STMicroelectronics | LQFP-144, DS11532 pin table |
| U_IMU | BMI088 | Bosch Sensortec | 6-axis IMU, SPI |
| U_GNSS | ZED-F9P-04B | u-blox | RTK GNSS module |
| U_DES | MAX96712GTB/V+ | Analog Devices | GMSL2 quad deserializer, TQFN-56 |
| U_POCP | MAX20087ATPA/VY+ | Analog Devices | quad camera PoC protector |
| U_CAN1/2 | ISOW1044DFMR | Texas Instruments | isolated CAN + isoPower |
| U_CANFD0 | TCAN1044AVDRBRQ1 | Texas Instruments | CAN FD transceiver |
| U_SER1ISO1/2 | ADuM5401CRWZ / ADuM1201CRZ | Analog Devices | isolator + isoPower |
| U_SER1b | THVD1450DR | Texas Instruments | RS-485 transceiver |
| U_SER1c,U_SER2 | TRS3221EIPWR | Texas Instruments | RS-232 transceiver |
| U_WDT | TPS3430WDRCR | Texas Instruments | window watchdog |
| U_OUT1-4 | BTF3050TE | Infineon | 3 A low-side smart switch |
| U_DI1-3 | ISO1212DBQR | Texas Instruments | isolated 24 V digital input |
| K1,K2 | SFS2-L-DC5V | Panasonic | force-guided safety relay, 2a2b |
| K3 | TQ2-5V | Panasonic | reset relay 2 Form A |
| Connectors | TE/Molex/JST/Hirose/Amphenol/Wurth/Phoenix/Rosenberger | per BOM | all MPNs in hardware/design.py |
| Passives | Yageo/Murata/Panasonic/Coilcraft/Vishay | per BOM | AEC-Q200 preferred, X7R/X7S derated |
