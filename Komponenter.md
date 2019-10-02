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
   - [This is horizontal and solderable.](https://www.digikey.no/product-detail/en/te-connectivity-amp-connectors/1932638-3/A117902CT-ND/4729915)
   - Stuff required to make USB-A work:
     - [ESD protection.](https://www.digikey.no/product-detail/en/texas-instruments/TPD3S014TDBVRQ1/296-44163-1-ND/6023575)
 - Micro-USB B:
   - [I dunno this looks fine to me.](https://www.digikey.no/product-detail/en/gct/USB3076-30-A/2073-USB3076-30-ACT-ND/9859706)
 - LEDs, [greens](https://www.digikey.no/product-detail/en/qt-brightek-qtb/QBL7IG60D/1516-1350-ND/9354274) and [reds](https://www.digikey.no/product-detail/en/qt-brightek-qtb/QBL8R60D/1516-1359-ND/9354283)!
 - [Crystal???](https://www.digikey.no/product-detail/en/abracon-llc/ABLS-48.000MHZ-B2-T/535-9083-1-ND/675600) It's big but at least it can be hand soldered right?
- [10-pin Header](https://www.digikey.no/product-detail/en/amphenol-icc-fci/67997-410HLF/609-3243-ND/1878475)
- [14-pin Header](https://www.digikey.no/product-detail/en/amphenol-icc-fci/67996-114HLF/609-3491-ND/1657807)
- [20-pin Header](https://www.digikey.no/product-detail/en/amphenol-icc-fci/67996-420HLF/609-3221-ND/1878553)

And the tiny, not-so-glamorous bits...

NOTE: I just used the bill of materials located in `PCB/Synthesizer_Bill.html`. In other words, if anything is wrong with the schematic, it won't be caught here. If you want to add onto this list, I recommend using that list too, it's a lot less effort. TODO: replace the three kinds of polarized capacitors, the three missing resistors, ~and the five(!) ferrite beads~.

- [Push switch](https://www.digikey.no/product-detail/en/c-k/PTS645SM43SMTR92-LFS/CKN9112TR-ND/1146840)
- Coils: 
  - 2 of [1.5u](https://www.digikey.com/product-detail/en/tdk-corporation/SPM3015T-1R5M/445-172353-1-ND/4917969) 
  - 1 of [2.2u](https://www.digikey.com/product-detail/en/tdk-corporation/SPM3015T-2R2M/445-172354-1-ND/4917970) 
  - that's what the professor used anyway. Free work :100: 
- Polarized
  - 1 of [100u](https://www.digikey.no/product-detail/en/nichicon/UVR1A101MDD6TP/493-12750-1-ND/4328357)
  - 6 of [10u](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ECE-A1CKS100I/P19580CT-ND/6109478)
  - 1 of [330u](https://www.digikey.no/product-detail/en/nichicon/UVY1C331MED1TD/493-12897-1-ND/4328514)
- Unpolarized capacitors - I'm choosing TDK as producer since they made the coils too, no brainpowers used here. [Filter](https://www.digikey.no/products/en/capacitors/ceramic-capacitors/60?k=capacitor&k=&pkeyword=capacitor&sv=0&sf=1&FV=400007%2C1f140000%2Cffe0003c%2Cfffc01bd%2C11401c5&quantity=1&ColumnSort=0&page=1&stock=1&pageSize=25) I used. Here's the shopping list:
  - 19 of [0.1u/100n](https://www.digikey.no/product-detail/en/tdk-corporation/C2012X7R2A104K125AA/445-1418-1-ND/569084)
  - 3 of [100u](https://www.digikey.no/product-detail/en/tdk-corporation/C3216JB0J107M160AB/445-11676-1-ND/3953342)
  - 1 if [150u](https://www.digikey.no/product-detail/en/murata-electronics/GRM31CR60J157ME11L/490-13969-1-ND/6155799)
  - 2 of [1u](https://www.digikey.no/product-detail/en/tdk-corporation/C2012X8R1C105K125AB/445-8829-1-ND/3248214)
  - 3 of [10u](https://www.digikey.no/product-detail/en/tdk-corporation/C3216X5R1C106K160AA/445-4052-1-ND/1965698)
  - 2 of [47u](https://www.digikey.no/product-detail/en/tdk-corporation/C3216X6S1A476M160AC/445-6010-1-ND/2444051)
  - 12 of [4.7u](https://www.digikey.no/product-detail/en/tdk-corporation/C3216X7R1E475K160AC/445-1606-1-ND/634401)
  - 21 of [0.47u/470n](https://www.digikey.no/product-detail/en/tdk-corporation/C2012X7S2A474K125AE/445-8888-1-ND/3283742)
  - 6 of [22u](https://www.digikey.no/product-detail/en/tdk-corporation/C3216X5R1C226M160AB/445-6001-1-ND/2444042)
  - 1 of [3.3n](https://www.digikey.no/product-detail/en/tdk-corporation/C2012C0G1H332J060AA/445-7509-1-ND/2733581)
  - 2 of [2.2u](https://www.digikey.no/product-detail/en/tdk-corporation/C3216X7S2A225K160AB/445-5207-1-ND/2116342)
  - 2 of [2.2n](https://www.digikey.no/product-detail/en/tdk-corporation/C2012C0G1H222J060AA/445-7507-1-ND/2733579)
- Resistors:
  - [Filter](https://www.digikey.no/products/en/resistors/chip-resistor-surface-mount/52?k=&pkeyword=&sv=0&v=10&sf=1&FV=c0172%2C1f140000%2Cffe00034%2C400007&quantity=&ColumnSort=0&page=1&stock=1&pageSize=25), but didn't find anything lower than 47Ohm on this one.
  - 1 of [2.4k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB242V/P2.4KBCCT-ND/3069681)
  - 2 of [10k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB103V/P10KBCTR-ND/3070742)
  - 4 of [4.7k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB472V/P4.7KBCTR-ND/3071044)
  - 1 of [330](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB331V/P330BCCT-ND/3069744)
  - 1 of [30.1k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB3012V/P30.1KBCCT-ND/3069726)
  - 3 of [22.1k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB2212V/P22.1KBCCT-ND/3069662)
  - 2 of [100k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB104V/P100KBCCT-ND/3069522)
  - 1 of [6.81k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB6811V/P6.81KBCCT-ND/3069917)
  - 1 of [73.2k](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB7322V/P73.2KBCCT-ND/3069937)
  - 2 of [470](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB471V/P470BCCT-ND/3069821)
  - 1 of [100](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB101V/P100BCCT-ND/3069515)
  - 1 of [160](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERA-8AEB161V/P160BCCT-ND/3069600)
  - 1 of [1](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERJ-8RQF1R0V/P1.0RCT-ND/250335)
  - 1 of [250](https://www.digikey.no/product-detail/en/stackpole-electronics-inc/RNCF1206TKY250R/RNCF1206TKY250RCT-ND/4928406)
  - 1 of [400](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERJ-8ENF4020V/P402FCT-ND/89472)
  - 2 of [33](https://www.digikey.no/product-detail/en/panasonic-electronic-components/ERJ-8GEYJ330V/P33ECT-ND/203315)
  - Okay, yes, the 400 one is actually 402. It's still within the bounds of what the LED can handle, so we should be good. Unless my math is off. :(
- [Ferrite bead](https://www.digikey.no/product-detail/en/wurth-electronics-inc/74279215/732-1629-1-ND/1639573)
- [Rotary potentiometer](https://www.digikey.no/product-detail/en/bourns-inc/PRS11S-N20F-503B1/PRS11S-N20F-503B1-ND/2638978)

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