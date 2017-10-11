* [[SystemVerilog output structure and interface encapsulation|SystemVerilog-Output#systemverilog-output-structure]]  
  * [[External registers and decoder hierarchy|Options-affecting-RTL-structure]]  
  * [[Decoder interface types|Decoder-and-child-region-interface-options]]
    * [[Example rdl showing use of different decoder interfaces|Hierarchical-decoder-example]]  
    * [[Decoder interface IO descriptions|SystemVerilog-Output#systemverilog-processor-io]]  
      * [[Parallel|SystemVerilog-Output#parallel-processor-interface]] interface  
      * [[Leaf|SystemVerilog-Output#leaf-processor-interface]] interface  
      * [[8 bit serial|SystemVerilog-Output#8-bit-serial-interface]] interface  
      * ([[8|SystemVerilog-Output#8-bit-ring-interface]]/[[16|SystemVerilog-Output#16-bit-ring-interface]]/[[32|SystemVerilog-Output#32-bit-ring-interface]]) bit ring interfaces
  * [[Secondary uP interfaces|Decoder-and-child-region-interface-options#secondary-up-interfaces]]  
  * [[Wrapper module/Interface encapsulation|SystemVerilog-Output#optional-wrapper-module]]  
  * [[Hardware side IO descriptions|SystemVerilog-Output#systemverilog-internal-logic-io]]
  * [[Coverage info in SystemVerilog output|SystemVerilog-Output#coverage-info-in-systemverilog-output]]
  * [[Using a gated clock for register logic|SystemVerilog-Output#using-a-gated-logic-clock]]

---
### SystemVerilog output structure

Ordt generates a module named _\<name\>\_pio_ for each addrmap specified in RDL.   Within _\<name\>\_pio_ two submodules are created: _\<name\>\_jrdl_decode_ and  _\<name\>\_jrdl_logic_ which contain the address decode and register logic, respectively.   
[[images/ordt_sv_blocks.png]]

Nested addrmaps will result in cascaded _\<name\>\_pio_ modules.  More information on generated RTL structure can be found [[here|Options-affecting-RTL-structure]].
   
---
### Optional wrapper module

If **use_interface**, **use_struct**, **use_new_interface**, or **use_new_struct** properties are specified in rdl, a systemverilog wrapper module _\<name\>\_pio\_iwrap_ will be created to provide interface encapsulated IO. See [[here|Using-SystemRDL-input#use_new_interface-and-use_interface-properties-added]] for additional information.   

[[images/ordt_iwrap.png]]
   
---
### SystemVerilog processor IO

Ordt generates the following decoder module IO that will be driven by processor logic.  7 processor interface forms are currently supported: parallel, leaf, ring8, ring16, ring32, and serial8.  The type can be specified via the **root_decoder_interface** ordt parameter for systemverilog output.

#### Parallel processor interface
The parallel interface type provides N bit parallel data buses for read/write data transfer.  The data width is determined by the largest register in the region being addressed.  Specify using **root_decoder_interface = parallel**.
   
[[images/ordt_default_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(PARALLEL)**_.  In this mode, the interface would typically drive a child_ **addrmap** _module using a parallel processor interface._


#### Leaf processor interface
The leaf interface type provides N bit parallel data buses for read/write transfer.  Specify using **root_decoder_interface = leaf**.  
   
[[images/ordt_leaf_io_table.png]]

#### 8 bit serial interface
The serial8 interface type provides a 8 bit data buses for read/write transfer.  Specify using **root_decoder_interface = serial8**.  
   
[[images/ordt_serial8_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(SERIAL8_Dn)**_.  In this mode, the interface would typically drive a child_ **addrmap** _module using a serial8 processor interface._


#### 8 bit ring interface
The ring8 interface type provides a 8 bit data buses for read/write transfer to multiple child decoders.  Specify using **root_decoder_interface = ring8**.  
   
[[images/ordt_ring8_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(RING8_Dn)**_.  In this mode, the interface would typically drive a child_ **addrmap** _module(s) using a ring8 processor interface._


#### 16 bit ring interface
The ring16 interface type provides a 16 bit data buses for read/write transfer to multiple child decoders.  Specify using **root_decoder_interface = ring16**.  
   
[[images/ordt_ring16_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(RING16_Dn)**_.  In this mode, the interface would typically drive a child_ **addrmap** _module(s) using a ring16 processor interface._


#### 32 bit ring interface
The ring32 interface type provides a 32 bit data buses for read/write transfer to multiple child decoders.  Specify using **root_decoder_interface = ring32**.  
   
[[images/ordt_ring32_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(RING32_Dn)**_.  In this mode, the interface would typically drive a child_ **addrmap** _module(s) using a ring16 processor interface._

   
---
### SystemVerilog internal logic IO

Ordt generates the following logic module IO for passing register and field information to user RTL.  All of the following signals are optional and depend on the SystemRDL properties specified.
   
   
#### Register field IO: 
   
[[images/ordt_field_io_table.png]]
   
   
#### Interrupt and halt IO:
    
[[images/ordt_intr_io_table.png]]
   
   
#### Counter field IO:
    
[[images/ordt_count_io_table.png]]
   
   
#### Bitwise field IO:
    
[[images/ordt_bit_io_table.png]]

---
### Coverage info in SystemVerilog output

Ordt can embed coverpoints for field data using the [[rtl_coverage|Using-SystemRDL-input#rtl_coverage-property-added]] rdl property or for basic counter/interrupt input signals using the [[include_default_coverage|Ordt-Control-Parameters#systemverilog-output-parameters]] control parameter. 

---
### Using a gated logic clock

By default, ordt will provide a single clock input (clk) that drives all sequential logic in the generated RTL.  If the **use_gated_logic_clock** control parameter is specified, a separate clock input (gclk) will be added to generated modules providing gated clock control of register logic. Generated decode modules will still use the ungated clock input (uclk) and will also provide a clock enable output that is activated upon module access by the uP and can be used to control an external clock gate. Note that control of gated clock logic in any address regions specified as external must be handled by the designer so that responses are generated correctly.

The **gated_logic_access_delay** access parameter can be used to delay start of transactions internal to the decoder by the specified number of clock cycles. Intent of this delay is to allow gated clocks from the external clock gate controlled by the decoder enable to stabilize before accessing register logic.

[[images/sv_structure/clock_gate.png]]