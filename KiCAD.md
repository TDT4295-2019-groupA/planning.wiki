some schematic planning here plz

***

# MCU PINS
| Pin name | Functionality Name | Description |
|---|---|---|
| PA0 | US3_TX #0 | USART3, MOSI. Use USART3 for I2S MCU->DAC as a fallback |
| PA1 | US3_RX #0 | USART3, MISO. Unused? |
| PA2 | US3_CLK #0 | USART3, CLK |
| PA3 | US3_CS #0 | USART3, CS. Used as the word-clock in I2S mode. |
| PB13 | HFXTAL_P | Crystal |
| PB14 | HFXTAL_N | Crystal |
| PD0 | US1_TX #1 | USART1, MOSI. Use USART1 for SPI MCU->FPGA |
| PD1 | US1_RX #1 | USART1, MISO | 
| PD2 | US1_CLK #1 | USART1, CLK |
| PD3 | US1_CS #1 | USART1, CS |
| PF0 | DBG_SWCLKTCK / BOOT_TX | JTAG MCU_debug |
| PF1 | DBG_SWDIOTMS | JTAG MCU_debug |
| PF2 | ? | JTAG MCU_debug |
| PF10 | USB_DM | |
| PF11 | USB_DP | |
| PF12 | USB_ID | "Used to detect the USB device type (A or B). Can be left unconnected if not in use" |