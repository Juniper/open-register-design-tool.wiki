TBD...

SystemVerilog output structure

Ordt generates a module named <name>_pio for each addrmap specified in RDL.   Within <name>_pio two submodules are created: <name>_jrdl_decode and  <name>_jrdl_logic which contain the address decode and register logic, respectively.   

Nested addrmaps will result in cascaded <name>_pio modules.

If use_interface or use_new_interface properties are specified in rdl, a systemverilog wrapper module <name>_pio_iwrap will be created to provide interface encapsulated IO.

SystemVerilog IO created by Ordt

Ordt generates the following module IO.

Primary processor IO: Generated for the root addrmap instance with root_decoder_interface = leaf


External register IO (type=DEFAULT): Generated on addrmap instances with root_decoder_interface = default and external(DEFAULT) address regions.

IO type is shown for external register interface on driving module.  IO types will be inverted on child addrmap module interfaces using default.

External register IO (type=SERIAL8_Dn): Generated on addrmap instances with root_decoder_interface = serial8 and external(SERIAL8_Dn) address regions.

IO type is shown for external register interface on driving module.  IO types will be inverted on child addrmap module interfaces using serial8.

External register IO (type=RING16_Dn): Generated on addrmap instances with root_decoder_interface = ring16 and external(RING16_Dn) address regions.

IO type is shown for external register interface on driving module.  IO types will be inverted on child addrmap module interfaces using ring16.

Interrupt and halt IO: 


Register field IO: 


Counter field IO: 


Bitwise field IO: 
