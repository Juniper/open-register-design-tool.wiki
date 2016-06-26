TBD...

###SystemVerilog output structure

Ordt generates a module named <name>_pio for each addrmap specified in RDL.   Within <name>_pio two submodules are created: <name>_jrdl_decode and  <name>_jrdl_logic which contain the address decode and register logic, respectively.   
[[images/ordt_sv_blocks.png]]

Nested addrmaps will result in cascaded <name>_pio modules.

If use_interface or use_new_interface properties are specified in rdl, a systemverilog wrapper module <name>_pio_iwrap will be created to provide interface encapsulated IO.   
[[images/ordt_iwrap.png]]

###SystemVerilog processor IO

Ordt generates the following module IO.

External register IO (type=DEFAULT): Generated on addrmap instances with root_decoder_interface = default and external(DEFAULT) address regions.
[[images/ordt_default_io_table.png]]

Primary processor IO: Generated for the root addrmap instance with root_decoder_interface = leaf
[[images/ordt_leaf_io_table.png]]

IO type is shown for external register interface on driving module.  IO types will be inverted on child addrmap module interfaces using default.

External register IO (type=SERIAL8_Dn): Generated on addrmap instances with root_decoder_interface = serial8 and external(SERIAL8_Dn) address regions.
[[images/ordt_serial8_io_table.png]]

IO type is shown for external register interface on driving module.  IO types will be inverted on child addrmap module interfaces using serial8.

External register IO (type=RING16_Dn): Generated on addrmap instances with root_decoder_interface = ring16 and external(RING16_Dn) address regions.
[[images/ordt_ring16_io_table.png]]

IO type is shown for external register interface on driving module.  IO types will be inverted on child addrmap module interfaces using ring16.

###SystemVerilog internal IO

Interrupt and halt IO: 
[[images/ordt_intr_io_table.png]]

Register field IO: 
[[images/ordt_field_io_table.png]]

Counter field IO: 
[[images/ordt_count_io_table.png]]

Bitwise field IO: 
[[images/ordt_bit_io_table.png]]
