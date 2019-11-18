Creating this page to compile a helpfull document for MCU-programming.

MCU quickstart:
1. Install Simplicity Studio 4, select EFM32GG11B420F2048G and the starter-kit EFM32GG-STK3700
2. Pull the microcontroller repository and File -> Import `microcontroller` into Simplicity Studio
3. Write some code and hit build
4. Connect to the starter-kit
5. Use the flash programmer to flash the resulting .hex-file to the starter-kit

Remember to set DEBUG MODE to t OUT to flash to the board, and to MCU to flash to the starter-kit.

- [MCU reference manual](https://www.silabs.com/documents/public/reference-manuals/efm32gg11-rm.pdf), it contains all the information about the registers, and how to work with the different MCU functionalities.
- [Programming Internal Flash Over the Serial Wire Debug Interface](https://www.silabs.com/documents/public/application-notes/an0062.pdf), will be usefull.
- [Standalone Programmer via the SWD Interface](https://www.silabs.com/documents/public/application-notes/AN1011-efm32-standalone-programmer.pdf), not very usefull, but might contain some information.

Flashing to SADIE:
1. Find a starter-kit and configure it as a SWD flasher.
2. Connect the starter-kit to the SADIE in the following way:

![STK3700 Jtag SWO pinout](https://i.imgur.com/Or6nT9u.png)
![SADIE MCU_DEBUG pinout](https://i.imgur.com/X8bgvHJ.png)

3. Connect the starter-kit to your computer and right-click -> Connect on `J-Link Silicon Labs` in "Debug Adapters" in Simplicity studio.
4. Right-click -> Device configuration and make sure that `EFM32GG11B420F2048GQ64` is selected as Part and that Debug mode is OUT in Adapter Configuration
5. Flash .hex as you normally would and test on SADIE!