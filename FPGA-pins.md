I will only note down the ones in use. There's so many ... :(

| Pin name | Pin type | Functionality | Friendly name |
|---|---|---|---|
| L13 | IO_L4P_T0_D04_14 | Left-right word clock. (See DAC information.) | io_i2s_lrck |
| K13 | IO_L4N_T0_D05_14 | Audio data. (See DAC information.) | io_i2s_data |
| M14 | IO_L5P_T0_D06_14 | Bit clock. (See DAC information.) | io_i2s_bclk |
| L14 | IO_L5N_T0_D07_14 | System master clock. (See DAC information.) | io_i2s_sck |
| M16 | IO_L7P_T0_D04_14 | SPI_MOSI | spi_mosi |
| N16 | IO_L7N_T0_D05_14 | SPI_MISO | spi_miso |
| P15 | IO_L8P_T0_D06_14 | SPI_CLK | spi_clk |
| P16 | IO_L8P_T0_D07_14 | SPI_CS | spi_cs |
| R15 | IO_L9P_T1_DQS_14 | RED LED - drive at 8mA | led_red |
| R16 | IO_L9N_T1_DQS_D13_14 | GREEN LED - drive at 8mA | led_green |
| T14 | IO_L10P_T1_D14_14 | reset | mcu[0] |
| T15 | IO_L10N_T1_D15_14 | MCU extra 2 (undefined bridge between the two) | mcu[1] |
| N13 | IO_L11P_T1_SRCC_14 | Accidentally connected to extra 2, so, useless. :) |
| P13 | IO_L11N_T1_SRCC_14 | MCU extra 4 (undefined bridge between the two) | mcu[2] |
| N11 | | clock input from oscillator | clock |

# How to connect to the damn thing on PCB
Facing north (micro USB):

| Desc | Left | Right | Desc |
|---|:---:|:---:|---|
| GND | O | O | VREF |
| GND | O | O | TMS |
| GND | O | O | TCK |
| GND | O | O | TDO |
| GND | O | O | TDI |
| GND | O | O | Nope |
| GND | O | O | Nope |

Leave HALT/INIT/WP floating, it's a waste of space