# Arches rev-A — Safety Chain FMEA (Category 3 structure, no PL claim)

| Fault | Effect | Mitigation / detection |
|---|---|---|
| K1 or K2 NO contact weld | SAFE_OUT cannot open on demand | Force-guided NC2 opens reset path; K1_FB/K2_FB discrepancy detected by STM32; T11 weld test |
| K1/K2 coil FET short | Relay remains energised | K3 reset path only starts from both NC contacts; E-stop in series breaks coil current; watchdog gate in series |
| K3 reset relay weld | Reset bridge stays closed | E-stop contact in coil path; SAFE_OUT still requires K1 & K2 NO; monitored K3_FB |
| Q_SAFE_A/B short | Coil cannot be de-energised by STM32 | E-stop contact in series with coil; SAFE_EN_A/B AND WDO gate; redundant channel |
| STM32 stuck high/low | Loss of safe enable / reset | SAFE_EN_A/B hardware AND with TPS3430 WDO; watchdog timeout opens both coils |
| Watchdog failure | No timeout on MCU hang | TPS3430 external window watchdog, WDO gates U_SAFEAND1/2; T11 stops kicks |
| AND gate stuck high | Enables coil without MCU/WDT | Independent U_SAFEAND1/2 per channel; feedback NC1 monitored separately |
| Wire short A-B | Both E-stop channels see closed | Discrepancy time monitored by STM32 (ESTOP_A_MON/B_MON); T11 short test |
| RESET_IN stuck low/high | Unintended restart | Edge-triggered 200 ms pulse only on falling edge if both channels closed and relays released |
| +5V_SAFE loss | Relays drop | Fail-safe de-energised state; LED_ESTOP on |
