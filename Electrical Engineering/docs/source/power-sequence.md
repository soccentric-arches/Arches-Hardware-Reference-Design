# Arches rev-A — Power Sequencing

```text
VIN 9-36V -> F1 -> TVS -> CMC -> LTC4368 (UV 8V / OV 38V) -> LM5069 (ILIM 14A)
  -> +3V3_AON (LMR36006) + +5V_SAFE (LMR36006) always on
  -> STM32 boots A/B bootloader; waits IGN (J_PWR pin3) or SW_PWR
  -> STM32 reads MODULE_ID (pin 217) -> sets VDD_SOM (5V Nano / 12V NX)
  -> STM32 enables SOM_VDD_EN (PF2), then POWER_EN (pin 237 via Q_PWREN)
  -> module drives SYS_RESET# high = SOM_PWR_GOOD (1.8V->3.3V via U_LS9)
  -> SOM_PWR_GOOD enables +1V8_CAR and (with 3V3_EN) U_ENAND -> +3V3_SYS
  -> STM32 enables 5V_EN -> +5V_SYS; Linux enables WWAN/PoC/port switches
Shutdown: power button/SHUTDOWN_REQ#/IGN low -> graceful Linux halt -> POWER_EN low
Discharge: SYS_RESET# low -> SOM_PWR_GOOD low -> U_ENAND off, Q_DIS1/Q_DIS2
  connect R_DIS1 (3.4 Ohm) to +3V3_SYS and R_DIS2 (22 Ohm) to +1V8_CAR
Recovery: SW_REC/FT ch D pulls FORCE_RECOVERY# low; USB0 is on J_REC directly
```

No carrier signal may drive a module pin while VDD_SOM is off: all Orin-facing
level shifters have A side on +1V8_CAR, or open-drain FETs/IOFF buffers gated by
`SOM_PWR_GOOD`. The service path uses cable-powered FT4232H + U_LSSVC1–3.
