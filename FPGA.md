![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/fpga.svg)

# Cisel3 resource:

 - [freechipsproject chisel3 wiki](https://github.com/freechipsproject/chisel3/wiki/Builtin-Operators)
 - [ucb-bar chisel3 wiki](https://github.com/ucb-bar/chisel3-wiki)
 - [chisel3 cheatsheet](https://pvv.ntnu.no/~pederbs/dmpro/chisel-cheatsheet3.pdf)

## links:

https://opencores.org/projects/i2s_interface
https://www.xilinx.com/products/intellectual-property/audio-i2s.html

# how to get Vivado running:

Ask peder for the download on slack, trust me.

https://wiki.archlinux.org/index.php/Xilinx_Vivado

# Building and testing (wip)

![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/build.png)


# constraints
Vivado constraints fil for xilinx arty dev board:
```
## Arty Board Constraints

## Clock
set_property -dict {PACKAGE_PIN E3  IOSTANDARD LVCMOS33} [get_ports {CLK}];
create_clock -add -name sys_clk_pin -period 10.00 \
    -waveform {0 5} [get_ports {CLK}];

## Switches
set_property -dict {PACKAGE_PIN A8  IOSTANDARD LVCMOS33} [get_ports {sw[0]}];
set_property -dict {PACKAGE_PIN C11 IOSTANDARD LVCMOS33} [get_ports {sw[1]}];
set_property -dict {PACKAGE_PIN C10 IOSTANDARD LVCMOS33} [get_ports {sw[2]}];
set_property -dict {PACKAGE_PIN A10 IOSTANDARD LVCMOS33} [get_ports {sw[3]}];

## LEDs
set_property -dict {PACKAGE_PIN H5  IOSTANDARD LVCMOS33} [get_ports {led[0]}]; 
set_property -dict {PACKAGE_PIN J5  IOSTANDARD LVCMOS33} [get_ports {led[1]}];
set_property -dict {PACKAGE_PIN T9  IOSTANDARD LVCMOS33} [get_ports {led[2]}];
set_property -dict {PACKAGE_PIN T10 IOSTANDARD LVCMOS33} [get_ports {led[3]}];
```
