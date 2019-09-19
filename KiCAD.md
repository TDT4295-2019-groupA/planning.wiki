some schematic planning here plz

***

# MCU PINS
| Pin name | Functionality Name | Description |
|---|---|---|
| PB13 | HFXTAL_P | Crystal |
| PB14 | HFXTAL_N | Crystal |
| PD0 | US1_TX #1 | USART1, MOSI. Use USART1 for SPI MCU->FPGA |
| PD1 | US1_RX #1 | USART1, MISO | 
| PD2 | US1_CLK #1 | USART1, CLK |
| PD3 | US1_CS #1 | USART1, CS |
| PD9 | US4_TX #1 | USART4, MOSI. Use USART4 for I2S MCU->DAC as a fallback |
| PD10 | US4_RX #1 | USART4, MISO. (Unused?)| 
| PD11 | US4_CLK #1 | USART4, CLK |
| PD12 | US4_CS #1 | USART4, CS. Used as the word-clock in I2S mode. |
| PF0 | DBG_SWCLKTCK / BOOT_TX | JTAG MCU_debug |
| PF1 | DBG_SWDIOTMS | JTAG MCU_debug |
| PF2 | ? | JTAG MCU_debug |