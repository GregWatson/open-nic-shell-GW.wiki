# Welcome to the open-nic-shell-GW wiki!

Changes Made:

{ul}
{li} Instantiate extra debug hardware in the QDMA: In src/qdma_subsystem/vivado_ip/qdma_no_sriov_auXXX.tcl (XXX = your board) add this setting:
{pre}
  CONFIG.debug_mode {DEBUG_REG_ONLY}
{/pre}

{/ul}