![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/fpga.svg)

# Cisel3 resource:

 - [freechipsproject chisel3 wiki](https://github.com/freechipsproject/chisel3/wiki/Builtin-Operators)
 - [ucb-bar chisel3 wiki](https://github.com/ucb-bar/chisel3-wiki)
 - [chisel3 cheatsheet](https://pvv.ntnu.no/~pederbs/dmpro/chisel-cheatsheet3.pdf)

## links:

https://opencores.org/projects/i2s_interface
https://www.xilinx.com/products/intellectual-property/audio-i2s.html

# how to get Vivado running:

Ask for the download link on slack, trust me. (probably illegal to share publically)

Run the installer. On Linux I recommend installing to `/opt/Xilinx`

In linux, after finishing the install, run:
```sh
/opt/Xilinx/Vivado/2019.1/data/xicom/cable_drivers/lin64/install_script/install_drivers/install_digilent.sh
```

to install usb drivers, this is not needed on windows. just make sure you

The Arch guys knows their stuff if something isn't working:
https://wiki.archlinux.org/index.php/Xilinx_Vivado

- Install tutorial: https://reference.digilentinc.com/learn/software/tutorials/vivado-install-guide/start
- Usage tutorial: https://timetoexplore.net/blog/arty-fpga-verilog-01



our workdirectory is the folder `vivado` in the [FPGA](https://github.com/TDT4295-2019-groupA/FPGA) repo

# Building and testing (wip)

![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/build.png)


# constraints

Constraints describe things like IO ports and the clock. A mapping if you may.

Vivado constraints for the xilinx arty dev board:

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

## Buttons
set_property -dict {PACKAGE_PIN D9  IOSTANDARD LVCMOS33} [get_ports {btn[0]}];
set_property -dict {PACKAGE_PIN C9  IOSTANDARD LVCMOS33} [get_ports {btn[1]}];
set_property -dict {PACKAGE_PIN B9  IOSTANDARD LVCMOS33} [get_ports {btn[2]}];
set_property -dict {PACKAGE_PIN B8  IOSTANDARD LVCMOS33} [get_ports {btn[3]}];
```
