# Welcome to the open-nic-shell-GW wiki!

Changes Made:

* Added DDR4 controller (Xilinx MIG 2.2) for the Alveo U250 board.

* Added some registers at BAR 2, 0x101000 (unused dummy area of Box_250mhz) to drive the DDR4 controller. These registers let you write to the DDR4 memory and then read it back using simple reg read/writes.

* Building with loopback plugin: 
`vivado -mode tcl -source build.tcl -tclargs -board au250 -impl 1 user_plugin /home/gwatson/open-nic-shell-GW/plugin/loop/ -num_cmac_port 2 -num_phys_func 2`