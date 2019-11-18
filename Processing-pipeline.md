Pipeline overview:

![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/processing_pipeline.svg)

# Explanation

### Input
 - The board has two ways of receiving input, either through USB or the on board buttons.

### MCU
 - The MCU reveives the input as MIDI-packets, and discards everything except note-on and note-off events. It then processes the MIDI-packets into generator-updates, and deliver them 
   to the FPGA using SPI.

### FPGA
 - The FPGA receives the generator-updates and updates its generators accordingly. The generators generates sound-samples 
   which is added togeather by the FPGA-adder and sent through I2C to the DAC.
 - The FPGA can also receive global-state-updates, which is used to update the FPGA-state used by the generator to generate sound samples.

### DAC
 - The DAC receives digital sound samples from the FPGA and converts them to an analog sound signal.