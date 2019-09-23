Pins not on this list do not physically exist on the MCU.

| Pin name | Functionality Name | Description |
|---|---|---|
| PA0 | Overcurrent | Shut off VBUS if I > 500mA |
| PA1 | Soft-mute | Controls muting of the DAC. See DAC data sheet for how to operate this. |
| PA2 |  | Unused |
| PA3 |  | Unused |
| PA4 |  | Unused |
| PA5 |  | Unused |
| PA12 |  | Unused |
| PA13 |  | Unused |
| PA14 |  | Unused |
| PB3 |  | Unused |
| PB4 |  | Unused |
| PB5 |  | Unused |
| PB6 |  | Unused |
| PB7 |  | Unused |
| PB8 |  | Unused |
| PB11 |  | Unused |
| PB13 | HFXTAL_P | Crystal |
| PB14 | HFXTAL_N | Crystal |
| PC4 | | Unused |
| PC5 | | Unused |
| PC6 | | Unused |
| PC7 | | Unused |
| PD0 | US1_TX #1 | USART1, MOSI. Use USART1 for SPI MCU->FPGA |
| PD1 | US1_RX #1 | USART1, MISO | 
| PD2 | US1_CLK #1 | USART1, CLK |
| PD3 | US1_CS #1 | USART1, CS |
| PD4 | done | FPGA sets this when it's done flashing and is ready for communication |
| PD5 | program_b | Set this pin high to reflash (ie reset) the FPGA |
| PD6 | | Unused |
| PD7 | | Unused |
| PD8 | | Unused |
| PE4 | | Unused |
| PE5 | | Unused |
| PE6 | | Unused |
| PE7 | | Unused |
| PE8 | | Unused |
| PE9 | | Unused |
| PE10 | | Unused |
| PE11 | | Unused |
| PE12 | | Unused |
| PE13 | | Unused |
| PE14 | | Unused |
| PE15 | | Unused |
| PF0 | DBG_SWCLKTCK / BOOT_TX | JTAG MCU_debug |
| PF1 | DBG_SWDIOTMS | JTAG MCU_debug |
| PF2 | ? | JTAG MCU_debug |
| PF5 | USB_VBUSEN |  |
| PF10 | USB_DM | USB D- |
| PF11 | USB_DP | USB D+ |
| PF12 | USB_ID | "Used to detect the USB device type (A or B). Can be left unconnected if not in use" |

![USB pin description.](https://i.imgur.com/487ZRE1.png)
From page 1454 of the EFM32GG11 reference manual.[Here it is. Don't print it out.](https://www.silabs.com/documents/public/reference-manuals/efm32gg11-rm.pdf)