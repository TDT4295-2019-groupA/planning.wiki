![](https://raw.githubusercontent.com/TDT4295-2019-groupA/FPGA/master/graphs/diagrammer/TopModule_hierarchy.dot.svg)

# Cisel3 resources:

 - [freechipsproject chisel3 wiki](https://github.com/freechipsproject/chisel3/wiki/Builtin-Operators)
 - [ucb-bar chisel3 wiki](https://github.com/ucb-bar/chisel3-wiki)
 - [chisel3 cheatsheet](https://pvv.ntnu.no/~pederbs/dmpro/chisel-cheatsheet3.pdf)

# How to get Vivado working:

[Download](http://pvv.ntnu.no/~pederbs/filer/Xilinx_Vivado_SDK_2019.1_0524_1430.tar.gz)

if on linux, run:

```sh
sudo mkdir -p /opt/Xilinx
sudo chmod a+rw /opt/Xilinx
```

Run the installer file `xsetup` from the download. On Linux I recommend installing to `/opt/Xilinx`

to install the USB drivers, (not needed on windows), just make sure after finishing the install you run:
```sh
cd /opt/Xilinx/Vivado/2019.1/data/xicom/cable_drivers/lin64/install_script/install_drivers && sudo ./install_drivers
```

The Arch guys knows their stuff if something isn't working:
https://wiki.archlinux.org/index.php/Xilinx_Vivado

our Vivado workdirectory is the folder `vivado` in the [FPGA](https://github.com/TDT4295-2019-groupA/FPGA) repo
There should be a project called `tut01` there.

## Visual Vivado install tutorial

Yes, all the options scare me as well. Just make sure you have parts needed for Artix 7.

https://reference.digilentinc.com/learn/software/tutorials/vivado-install-guide/start

## GUI usage tutorial

https://timetoexplore.net/blog/arty-fpga-verilog-01

*(The gui is not good, just do as the section below says)*


# Running, the hacker way

*(sadly linux only)*

Everything in this section happens in the [FPGA](https://github.com/TDT4295-2019-groupA/FPGA) repo.

**tl;dr**, just run:

```sh
make && make upload
```

or if you're impatient:
```sh
make FAST=1 && make upload; mpv "http://pvv.ntnu.no/~pederbs/filer/TFH_MadameC_Sing.wav"
```

Our settings are located at the top of the `Makefile`

`sbt`, `yosys`, `firrtl` and Vivado installed in `/opt/Xilinx` is required for this whole flow to work

If, for whatever reason, you get an error message saying you're missing libtinfo.so.6 or some other library, you might want to do something like this:

```sh
sudo ln -s /usr/lib/libtinfo.so.6 /usr/lib/libtinfo.so.5
```

## Graphs

These are written to `graphs/`

```sh
make graphs -j4
```

## Tests

```sh
sbt test
```

## Dump the FIRRTL HDL description

```sh
sbt "run TopModule TopModule.fir"
```

## Compile FIRRTL to Verilog HDL

For each file:

```sh
firrtl -i myfile.fir -o myfile.v
```

## Synth Verilog into a FPGA bitfile

Make the netlist:

```sh
./scripts/synth_netlist.sh TopModule my_netlist.edif <list of verilog files>
```

Make the bitfile for arty 7:

```sh
./scripts/synth_bitfile.sh TopModule xc7a35ticsg324-1L constraints-xc7a35ticsg324-1L.xdc my_netlist.edif my_bitfile.bit 
```

to skip some RTL optimizations, run the above commands with the parameter `FAST` prepended


## Flashing the bitfile to the FPGA

```sh
./scripts/upload_bitfile.sh my_bitfile.bit
```

# Constraints

Constraints describe things like IO ports and the clock. A mapping if you may.

The sane format to use here would be the .ucf (User Constrains File) file format, but Vivado is <s>old</s> NEW and proprietary and therefore uses .xdc instead

Our constraints are in `synthesizer/constraints-*.xdc`

Mapping constraints to chisel variables is easy. Take this program:
```scala
class TopBundle extends Bundle {
  val gpio = Output(UInt(1.W))
  val gpio2 = Output(UInt(1.W))
}

class Top() extends Module {
  val io = IO(new TopBundle)
  val reggie = RegNext(Bool(), true.B)
  io.gpio := reggie
  io.gpio2 := 1.U
}
```
Here, the ports we have defined are io_gpio and io_gpio2. To map these outputs to pins P9 and R10, do this:
```
set_property -dict { PACKAGE_PIN P9   IOSTANDARD LVCMOS33 } [get_ports { io_gpio }]; 
set_property -dict { PACKAGE_PIN R10   IOSTANDARD LVCMOS33 } [get_ports { io_gpio2 }]; 
```
You can just copy paste this and change variable names and pins. Let's say you instead have defined `val gpio = Output(UInt(2.W))`, you do this to map each bit to a pin:
```
set_property -dict { PACKAGE_PIN P9   IOSTANDARD LVCMOS33 } [get_ports { io_gpio[0] }]; 
set_property -dict { PACKAGE_PIN R10   IOSTANDARD LVCMOS33 } [get_ports { io_gpio[1] }]; 
```
tadaaaa