# Komponenter

Vår supplier:
https://www.digikey.no

Prøv å finne følgende:

 - DAC
   - [This one](https://www.digikey.no/product-detail/en/texas-instruments/PCM5100APWR/296-36705-2-ND/3902405) or [this one](https://www.digikey.no/product-detail/en/cirrus-logic-inc/CS4344-DZZ/598-1634-ND/2024877)? The former has two channels and high sampling rate but only speaks I2C, the latter has lower sampling rate and only one channel but speaks SPI. We'll probably run with the former, since it's easy enough to dial back sampling rate and make the FPGA output I2C.
   - [This one](https://www.digikey.no/product-detail/en/texas-instruments/PCM5102APWR/296-36707-2-ND/3727211), the PCM5102, is marginally better, so we'll use that.
   - The schematic for the PCM510x is already in KiCad!
   - [Data sheet for PCM510x.](https://www.ti.com/lit/ds/symlink/pcm5100a.pdf)
 - FPGA: (Currently XC7A100T-1FTG256C)
   - [Maybe this?](https://www.digikey.no/product-detail/en/xilinx-inc/XC7A100T-1FTG256C/122-1882-ND/3925807) It's pretty expensive though, but definitely in the upper range. [Here's the filter I used on Digikey.](https://www.digikey.no/products/en/integrated-circuits-ics/embedded-fpgas-field-programmable-gate-array/696?FV=ffec87b9%2Cfffc007a%2C402ec0%2C1f140000%2Cffe002b8&quantity=0&ColumnSort=0&page=1&stock=1&k=FPGA&pageSize=25&pkeyword=FPGA) The sheets below cover the entire range of Artix-7 anyway.
   - [Series overview.](https://www.xilinx.com/support/documentation/data_sheets/ds180_7Series_Overview.pdf) Not incredibly useful, it's mostly just a list of features. It will probably be used sparingly.
   - [Data sheet.](https://www.xilinx.com/support/documentation/data_sheets/ds181_Artix_7_Data_Sheet.pdf) More useful.
   - Parts related to FPGA:
     - [Flash chip.](https://www.digikey.no/product-detail/en/cypress-semiconductor-corp/S25FL127SABMFI103/428-4028-2-ND/4833739) Lecturer used it, so we use it too :)
     - [Oscillator.](https://www.digikey.no/product-detail/en/sitime/SIT2024BM-S1-33E-16.000000E/1473-30164-2-ND/7221768) This one is 16MHz. I think that's reasonable, FPGA people can smack me over the head if it isn't. 
 - EFM32: (New! EFM32GG11B420F2048GQ64-B)
   - [Use this one.](https://www.digikey.no/product-detail/en/silicon-labs/EFM32GG11B420F2048GQ64-B/336-5524-ND/9451534) Similar to the previous one, but has USB support.
   - [~This one looks nice.~](https://www.digikey.no/product-detail/en/silicon-labs/EFM32GG11B120F2048GQ64-A/336-4499-ND/8546604) 53 GPIO, 2 UART and 6 USART that double as SPI, TQFP64 packaging, 72MHz. It can survive up to 85 degrees Celsius, so the impending apocalypse is no matter.
   - [Manufacturer page for the above](https://www.silabs.com/products/mcu/32-bit/efm32-giant-gecko-s1/device.efm32gg11b120f2048gq64).
   - [Corresponding starter kit.](https://www.silabs.com/products/development-tools/mcu/32-bit/efm32-giant-gecko-gg11-starter-kit) ~We probably only need one or two.~ Starter kits are provided by the lecturer.
   - [Application note.](https://www.silabs.com/documents/public/application-notes/an0002.1-efr32-efm32-series-1-hardware-design-considerations.pdf) PCB team will have to follow it religiously.
   - [Data sheet.](https://www.silabs.com/documents/public/data-sheets/efm32gg11-datasheet.pdf) p162 for pinout
 - PSU:
   - [This](https://www.digikey.no/product-detail/en/texas-instruments/TPS54325PWPR/296-24557-1-ND/2074508) and [this](https://www.digikey.no/product-detail/en/texas-instruments/TPS54294PWPR/296-30032-1-ND/2795677) is what was used in the PCB slides. Let's just use that.
 - Minijack:
   - [This works and has a builtin footprint in KiCAD.](https://www.digikey.no/product-detail/en/cui-inc/SJ-3523-SMT-TR/CP-3523SJTR-ND/281297)
 - USB-A:
   - [This is horizontal and solderable.](https://www.digikey.no/product-detail/en/amphenol-icc-fci/87583-3010RPALF/609-4946-2-ND/4266975)
   - Stuff required to make USB-A work:
     - [ESD protection.](https://www.digikey.no/product-detail/en/diodes-incorporated/D1213A-04SO-7/D1213A-04SO-7DITR-ND/3340450)
 - Micro-USB B:
   - [I dunno this looks fine to me.](https://www.digikey.no/product-detail/en/jae-electronics/DX4R005HJ5R2000/670-2674-2-ND/3903227)
 - LEDs, [greens](https://www.digikey.no/product-detail/en/qt-brightek-qtb/QBL7IG60D/1516-1350-ND/9354274) and [reds](https://www.digikey.no/product-detail/en/qt-brightek-qtb/QBL8R60D/1516-1359-ND/9354283)!
 - [Crystal???](https://www.digikey.no/product-detail/en/abracon-llc/ABLS-48.000MHZ-B2-T/535-9083-1-ND/675600) It's big but at least it can be hand soldered right?


## MIDI

### Midi Connector

Fant ingen på digikey...

https://www.sparkfun.com/products/9536

### MIDI keyboard

 - https://www.finn.no/bap/forsale/ad.html?finnkode=154902482 (80 meter unna der Peder bor) (solgt... ;( )
 - https://www.finn.no/bap/forsale/ad.html?finnkode=157426709 (Oslo)
 - https://www.finn.no/bap/forsale/ad.html?finnkode=156438593 (ikke langt unna, veldig søt, kanskje litt enkel)
   
   \^ Denne har ikke en MIDI port, bare usb...

### USB til MIDI kabel

Nice to have

 - https://www.123elektronikk.no/din-kabel/usb-midi-kabel-2-m.asp
 - https://www.finn.no/bap/forsale/ad.html?finnkode=157441387