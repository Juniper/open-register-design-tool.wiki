Descriptions of both the processor-facing and internal-facing IO ports in the generated RTL output are shown below.

---
### SystemVerilog processor IO

Ordt generates the following decoder module IO that will be driven by processor logic.  Several processor interface forms are currently supported: parallel, leaf, ring8, ring16, ring32, and serial8.  The type can be specified via the **root_decoder_interface** ordt parameter for systemverilog output.


#### Parallel processor interface
The parallel interface type provides N bit parallel data buses for read/write data transfer.  The data width is determined by the largest register in the region being addressed.  Specify using **root_decoder_interface = parallel**.
   
[[images/ordt_default_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(PARALLEL)** _- see_ [[here|Using-SystemRDL-input#external-type-modifier-support-added]] _for more info.  In this mode, the interface would typically drive a child_ **addrmap** _module using a parallel processor interface._

_Also note that IO names in the table above reflect the case where a child decoder is being driven by a parent decoder interface (thus the reg path is included in the names).  In the root decoder, simplified names will be used, eg. h2d_pio_dec_read, h2d_pio_dec_write, h2d_pio_dec_address, h2d_pio_dec_write_data, d2h_dec_pio_read_data, d2h_dec_pio_ack, d2h_dec_pio_nack, etc._


#### Parallel pulsed processor interface
The parallel_pulsed interface type is identical to the parallel type, except that input signals for initiating a read or write (*h2d_\<regname\>_re*, *h2d_\<regname\>_we*) expect a single cycle pulse high rather than remaining high until an ack/nack response.  Specify using **root_decoder_interface = parallel_pulsed**.


#### Leaf processor interface
The leaf interface type provides N bit parallel data buses for read/write transfer.  Specify using **root_decoder_interface = leaf**.  
   
[[images/ordt_leaf_io_table.png]]


#### 8 bit serial interface
The serial8 interface type provides a 8 bit data buses for read/write transfer.  Specify using **root_decoder_interface = serial8**.  
   
[[images/ordt_serial8_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(SERIAL8)** _- see_ [[here|Using-SystemRDL-input#external-type-modifier-support-added]] _for more info.  In this mode, the interface would typically drive a child_ **addrmap** _module using a serial8 processor interface._


#### 8 bit ring interface
The ring8 interface type provides a 8 bit data buses for read/write transfer to multiple child decoders.  Specify using **root_decoder_interface = ring8**.  
   
[[images/ordt_ring8_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(RING8)** _- see_ [[here|Using-SystemRDL-input#external-type-modifier-support-added]] _for more info.  In this mode, the interface would typically drive a child_ **addrmap** _module(s) using a ring8 processor interface._


#### 16 bit ring interface
The ring16 interface type provides a 16 bit data buses for read/write transfer to multiple child decoders.  Specify using **root_decoder_interface = ring16**.  
   
[[images/ordt_ring16_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(RING16)** _- see_ [[here|Using-SystemRDL-input#external-type-modifier-support-added]] _for more info.  In this mode, the interface would typically drive a child_ **addrmap** _module(s) using a ring16 processor interface._


#### 32 bit ring interface
The ring32 interface type provides a 32 bit data buses for read/write transfer to multiple child decoders.  Specify using **root_decoder_interface = ring32**.  
   
[[images/ordt_ring32_io_table.png]]

_* IO direction is shown for the primary processor interface on a generated decoder.  An complementary interface form with inverted IO direction will be generated for_ **register**/**regfile** _regions instanced using_ **external(RING32)** _- see_ [[here|Using-SystemRDL-input#external-type-modifier-support-added]] _for more info.  In this mode, the interface would typically drive a child_ **addrmap** _module(s) using a ring16 processor interface._

   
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

