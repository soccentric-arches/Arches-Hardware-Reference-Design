# Arches rev-A — Programming

## Jetson Orin module
- Recovery: hold SW_REC (internal, next to J_REC) or assert FT4232H ch D bit 0
  from J_SVC; connect host to J_REC (USB-C direct to USB0, no hub).
- Flash: `sudo ./l4t_initrd_flash.sh --external-device nvme0n1p1 ... jetson-orin-nano-devkit internal`
  (production module SKU selected by board config); writes QSPI + NVMe.
- No Jetson fuse blowing at CM; secure boot provisioning is a separate production step.

## STM32F767ZI
- Normal path: signed image over `/dev/ttyACM0` (MCP2221A, USART3 PD8/PD9 115200)
  into the dual-bank A/B bootloader at 0x08000000 (app 0x08040000).
- Fallback: USB DFU (USB2513B port 2, BOOT0 via MCP2221A GP1), ROM bootloader on
  USART1 PA9/PA10 via FT4232H ch C, or SWD via J_SWD/J_TC/FT ch B MPSSE.
- Production serial: STM32 OTP + FT4232H EEPROM serial string; see `ft4232-eeprom.md`.

## Service connector pin map
J_SVC is a USB 2.0 device port wired only to the cable-powered FT4232H:
ch A Orin UART2 console, ch B STM32 SWD (MPSSE), ch C STM32 console/test,
ch D control GPIO (recovery, resets, BOOT0). It is never connected to Orin USB.
