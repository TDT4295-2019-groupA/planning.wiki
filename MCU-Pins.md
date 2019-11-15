Pins not on this list do not physically exist on the MCU.

| Pin name | Functionality Name | Description |
|---|---|---|
| PA0 | Overcurrent (not in use!) | Shut off VBUS if I > 500mA |
| PA1 | Soft-mute | ~Controls muting of the DAC. See DAC data sheet for how to operate this.~ Currently soldered on to +3.3VA |
| PA2 | SW13 | Button #0 |
| PA3 | SW1 | Button #1 |
| PA4 | SW2 | Button #2 |
| PA5 | SW3 | Button #3 |
| PA12 | SW12 | Button #12 |
| PA13 | SW15 | Button #13 |
| PA14 | SW14 | Button #14 |
| PB3 | SW4 | Button #4 |
| PB4 | SW5 | Button #5 |
| PB5 | SW6 | Button #6 |
| PB6 | SW7 | Button #7 |
| PB7 | SW10 | Button #10 |
| PB8 | SW11 | Button #11 |
| PB11 | SW16 | Button #15 |
| PB13 | HFXTAL_P | Crystal |
| PB14 | HFXTAL_N | Crystal |
| PC4 | SW8 | Button #8 |
| PC5 | SW9 | Button #9 |
| PC6 | done | FPGA sets this to high when it's done flashing and is ready for communication |
| PC7 | program_b | Set this pin LOW to reflash (ie reset) the FPGA. Don't use for normal reset. Its active low. Kill me. |
| PD0 | US1_TX #1 | USART1, MOSI. Use USART1 for SPI MCU->FPGA |
| PD1 | US1_RX #1 | USART1, MISO | 
| PD2 | US1_CLK #1 | USART1, CLK |
| PD3 | US1_CS #1 | USART1, CS |
| PD4 | ADC0 / BUSADC0X / BUSADC0Y / APORT0XCH4 / APORT0YCH4 | ADC, potentiometer? |
| PD5 | ADC0 / BUSADC0X / BUSADC0Y / APORT0XCH5 / APORT0YCH5 | ADC, potentiometer? |
| PD6 | | LED #1 - use high drive strength! |
| PD7 | | LED #2 - use high drive strength! |
| PD8 | | LED #3? |
| PE4 | reset | Resets FPGA so it enters a defined state. |
| PE5 | TODO | Extra FPGA pins? |
| PE6 |  | Accidentally connected to PE5, so... useless... |
| PE7 | TODO | Extra FPGA pins? |
| PE8 | | Header |
| PE9 | | Header |
| PE10 | | Header (US0_TX #0, MOSI) |
| PE11 | | Header (US0_RX #0, MISO) |
| PE12 | US0_CLK #0 or CMU_CLK1 | Header (either USART0 clock, or clock output to drive FPGA) |
| PE13 | | Header (US0_CS #0) |
| PE14 | | Header |
| PE15 | | Header |
| PF0 | DBG_SWCLKTCK / BOOT_TX | JTAG MCU_debug |
| PF1 | DBG_SWDIOTMS | JTAG MCU_debug |
| PF2 | ? | JTAG MCU_debug |
| PF5 | USB_VBUSEN |  |
| PF10 | USB_DM | USB D- |
| PF11 | USB_DP | USB D+ |
| PF12 | USB_ID | "Used to detect the USB device type (A or B). Can be left unconnected if not in use" |

![USB pin description.](https://i.imgur.com/487ZRE1.png)
From page 1454 of the EFM32GG11 reference manual.[Here it is. Don't print it out.](https://www.silabs.com/documents/public/reference-manuals/efm32gg11-rm.pdf)

***
# MCU_GPIO
|||
|---|---|
|3.3V|PE8|
|PE9|PE10|
|PE11|PE12|
|PE13|PE14|
|PE15|GND|

MCU_GPIO label