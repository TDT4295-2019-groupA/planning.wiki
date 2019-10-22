I will only note down the ones in use. There's so many ... :(

| Pin name | Functionality | Friendly name |
|---|---|---|
| IO_L4P_T0_D04_14 | Left-right word clock. (See DAC information.) | dac_word |
| IO_L4N_T0_D05_14 | Audio data. (See DAC information.) | dac_data |
| IO_L5P_T0_D06_14 | Bit clock. (See DAC information.) | dac_bclk |
| IO_L5N_T0_D07_14 | System master clock. (See DAC information.) | dac_clk |
| IO_L7P_T0_D04_14 | SPI_MOSI | spi_mosi |
| IO_L7N_T0_D05_14 | SPI_MISO | spi_miso |
| IO_L8P_T0_D06_14 | SPI_CLK | spi_clk |
| IO_L8P_T0_D07_14 | SPI_CS | spi_cs |
| IO_L9P_T1_DQS_14 | RED LED - drive at 8mA | led_red |
| IO_L9N_T1_DQS_D13_14 | GREEN LED - drive at 8mA | led_green |
| IO_L10P_T1_D14_14 | MCU extra 1 (undefined bridge between the two) | mcu[0] |
| IO_L10N_T1_D15_14 | MCU extra 2 (undefined bridge between the two) | mcu[1] |
| IO_L11P_T1_SRCC_14 | Accidentally connected to extra 2, so, useless. :) |
| IO_L11N_T1_SRCC_14 | MCU extra 4 (undefined bridge between the two) | mcu[2] |

I'm not sure we're allowed to use SRCC like that...?
