# Arches rev-A — Derived Value Provenance

| Part / value | Parameter | Value | Source |
|---|---|---|---|
| LTC4368-1 divider R_OV1/R_OV2 | OV cut-off | 38 V ±3 % | LTC4368 datasheet UV/OV equations; spec D19 |
| LTC4368-1 divider R_UV1/R_UV2 | UV turn-on | 8.0 V | LTC4368 datasheet, §6.4 |
| LM5069 R_SNS_IN | ILIM 14 A | 5 mOhm | LM5069 datasheet eq. 2, §6.4 |
| R_SOM_TOP 52.3k / R_SOM_LO 10k | VDD_SOM Nano 5.00 V | 0.8*(1+52.3/10)=4.984 V (0.3 %) | LM5176 Vref 0.8 V, §6.5 |
| R_SOM_EXTRA 6.04k switched by Q_ID | VDD_SOM NX 12.0 V | 0.8*(1+52.3/(10||6.04))=11.95 V (0.4 %) | LM5176 datasheet, DG Table 6-1 |
| R_AON1 100k / R_AON2 43.2k | +3V3_AON | 3.315 V | LMR36006 Vref 1.0 V |
| R_5V1 100k / R_5V2 24.9k | +5V_SYS | 5.016 V | LM61495 Vref 1.0 V |
| R_331 100k / R_332 43.2k | +3V3_SYS | 3.315 V | LM61495 Vref 1.0 V |
| R_SAFE1 100k / R_SAFE2 24.9k | +5V_SAFE | 5.016 V | LMR36006 Vref 1.0 V |
| R_WW1 100k / R_WW2 19.3k | +3V7_WWAN | 3.709 V | TPS563300 Vref 0.6 V |
| R_POC1 140k / R_POC2 10k | +12V_POC | 12.00 V | LM5176 Vref 0.8 V |
| R_DIS1a/b 6.8 Ohm || = 3.4 Ohm | +3V3_SYS discharge | tau 1.6 ms with <=470 uF, <=1.5 ms to 1.5 V | DG §6.1, spec D17 |
| R_DIS2 22 Ohm | +1V8_CAR discharge | tau 0.48 ms with <=22 uF, <=4 ms | DG §6.1 |
| Encoder termination 120 Ohm, 22 Ohm series | V_rx/V_line | 120/(120+44)=0.73 | RS-422 receiver datasheet, §8.12 |
| Light-pipe length | 31.3 mm | 30+4-1.6-0.8-0.3 = 31.3 | YAML light_pipe.length |
| Power copper PWR_HI 2.5 mm / via 1 A per 0.3 mm drill | 14 A <=20 °C rise | IPC-2152 | EE §11.2/§11.3 |
