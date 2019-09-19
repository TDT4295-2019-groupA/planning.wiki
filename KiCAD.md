some schematic planning here plz

***

# MCU PINS
| Pin name | Functionality Name | Description |
|---|---|---|
| PB13 | HFXTAL_P | Crystal |
| PB14 | HFXTAL_N | Crystal |
| PC1 | | Reserved for buttons currently |
| PC2 | | Reserved for buttons currently |
| PC3 | | Reserved for buttons currently |
| PC4 | | Reserved for buttons currently |
| PC5 | | Reserved for buttons currently |
| PC6 | | Reserved for buttons currently |
| PC7 | | Reserved for buttons currently |
| PC8 | | Reserved for buttons currently |
| PC9 | | Reserved for buttons currently |
| PC10 | | Reserved for buttons currently |
| PC11 | | Reserved for buttons currently |
| PC12 | | Reserved for buttons currently |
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