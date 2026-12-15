# Arches rev-A — Udev Proposal

```udev
# MCP2221A CDC-ACM -> /dev/ttyACM0 and mcu-stm32 symlink
SUBSYSTEM=="tty", ATTRS{idVendor}=="04d8", ATTRS{idProduct}=="00dd", SYMLINK+="mcu-stm32"
# FT4232H service bridge (4 channels)
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6011", SYMLINK+="arches-svc-%n"
# u-blox ZED-F9P USB
SUBSYSTEM=="tty", ATTRS{idVendor}=="1546", ATTRS{idProduct}=="01a9", SYMLINK+="gnss0"
```
The manifest name `mcu-stm32` maps to `/dev/ttyACM0` via the MCP2221A; the HAL
primary I2C bus `/dev/i2c-1` is Orin I2C1 routed to J_EXP pins 3/5.
