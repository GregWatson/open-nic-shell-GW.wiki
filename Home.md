# Welcome to the open-nic-shell-GW wiki!

Changes Made:

* Instantiate extra debug hardware in the QDMA: In src/qdma_subsystem/vivado_ip/qdma_no_sriov_auXXX.tcl (XXX = your board) add this setting:
`  CONFIG.debug_mode {DEBUG_REG_ONLY}`

* Building with loopback plugin: 
`vivado -mode MODE -source build.tcl -tclargs -board au250 -post_impl 1 user_plugin /home/gwatson/open-nic-shell-GW/plugin/loop/ -num_cmac_port 2 -num_phys_func 2`