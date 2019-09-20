![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/fpga.svg)

# Cisel3 resources:

 - [freechipsproject chisel3 wiki](https://github.com/freechipsproject/chisel3/wiki/Builtin-Operators)
 - [ucb-bar chisel3 wiki](https://github.com/ucb-bar/chisel3-wiki)
 - [chisel3 cheatsheet](https://pvv.ntnu.no/~pederbs/dmpro/chisel-cheatsheet3.pdf)

## links:

https://opencores.org/projects/i2s_interface

https://www.xilinx.com/products/intellectual-property/audio-i2s.html

# how to get Vivado running:

Ask for the download link on slack, trust me.

Run the installer. On Linux I recommend installing to `/opt/Xilinx`

to install the USB drivers, (this is not needed on windows), just make sure after finishing the install you run:
```sh
/opt/Xilinx/Vivado/2019.1/data/xicom/cable_drivers/lin64/install_script/install_drivers/install_digilent.sh
```

The Arch guys knows their stuff if something isn't working:
https://wiki.archlinux.org/index.php/Xilinx_Vivado

our Vivado workdirectory is the folder `vivado` in the [FPGA](https://github.com/TDT4295-2019-groupA/FPGA) repo


## Visual Vivado install tutorial

Yes, all the options scare me aswell

https://reference.digilentinc.com/learn/software/tutorials/vivado-install-guide/start

## GUI usage tutorial

https://timetoexplore.net/blog/arty-fpga-verilog-01



# Running shit, the hacker way

Everything in this section happens in the [FPGA](https://github.com/TDT4295-2019-groupA/FPGA) repo.

tl;dr, just run `make && make upload`, settings are located in `synthesizer/config.sh`

`sbt`, Vivado installed in `/opt/Xilinx`, `yosys` and `firrtl` are required for the whole flow to work

## tests

```sh
sbt test
```

## dump the FIRRTL HDL description

in the 

```sh
sbt run
```

## Compile FIRRTL to Verilog HDL

For each file:

```sh
firrtl -i myfile.fir -o myfile.v
```

## Synth Verilog into a FPGA bitfile

First, edit `synthesizer/config.sh` to reflect your top module and FPGA board

```sh
cd synthesizer
./synth_verilog.sh # creates TOP_MODULE.bit along with a lot of other crap
```

## Flashing the bitfile to the FPGA

First, edit `synthesizer/config.sh` to reflect your top module and FPGA board

```sh
cd synthesizer
./upload_bitfile.sh
```



# Constraints

Constraints describe things like IO ports and the clock. A mapping if you may.

The sane format to use here would be the .ucf (User Constrains File) file format, but Vivado is old and proprietary and therefore uses .xdc instead

Here are the constraints for the Xilinx Arty dev board:

```
## Arty Board Constraints

## Clock
set_property -dict {PACKAGE_PIN E3  IOSTANDARD LVCMOS33} [get_ports {clock}];
create_clock -add -name sys_clk_pin -period 10.00 \
    -waveform {0 5} [get_ports {clock}];

## Switches
set_property -dict {PACKAGE_PIN A8  IOSTANDARD LVCMOS33} [get_ports {io_sw[0]}];
set_property -dict {PACKAGE_PIN C11 IOSTANDARD LVCMOS33} [get_ports {io_sw[1]}];
set_property -dict {PACKAGE_PIN C10 IOSTANDARD LVCMOS33} [get_ports {io_sw[2]}];
set_property -dict {PACKAGE_PIN A10 IOSTANDARD LVCMOS33} [get_ports {io_sw[3]}];

## LEDs
set_property -dict {PACKAGE_PIN H5  IOSTANDARD LVCMOS33} [get_ports {io_led[0]}];
set_property -dict {PACKAGE_PIN J5  IOSTANDARD LVCMOS33} [get_ports {io_led[1]}];
set_property -dict {PACKAGE_PIN T9  IOSTANDARD LVCMOS33} [get_ports {io_led[2]}];
set_property -dict {PACKAGE_PIN T10 IOSTANDARD LVCMOS33} [get_ports {io_led[3]}];

## Buttons
set_property -dict {PACKAGE_PIN D9  IOSTANDARD LVCMOS33} [get_ports {io_btn[0]}];
set_property -dict {PACKAGE_PIN C9  IOSTANDARD LVCMOS33} [get_ports {io_btn[1]}];
set_property -dict {PACKAGE_PIN B9  IOSTANDARD LVCMOS33} [get_ports {io_btn[2]}];
set_property -dict {PACKAGE_PIN B8  IOSTANDARD LVCMOS33} [get_ports {io_btn[3]}];
```
