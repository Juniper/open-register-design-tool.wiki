### Decoder and child region interface options

[[images/sv_structure/if_types.png]]

  * [[Example rdl showing use of different decoder interfaces|Hierarchical-decoder-example]]  
  * [[Decoder interface IO descriptions|SystemVerilog-IO-Descriptions#systemverilog-processor-io]]  
    * [[Parallel|SystemVerilog-IO-Descriptions#parallel-processor-interface]] interface  
    * [[Leaf|SystemVerilog-IO-Descriptions#leaf-processor-interface]] interface  
    * [[8 bit serial|SystemVerilog-IO-Descriptions#8-bit-serial-interface]] interface  
    * ([[8|SystemVerilog-Output#8-bit-ring-interface]]/[[16|SystemVerilog-Output#16-bit-ring-interface]]/[[32|SystemVerilog-Output#32-bit-ring-interface]]) bit ring interfaces
  * [[external keyword info|Using-SystemRDL-Input#external-type-modifier-support-added]]  

---
### Secondary uP interfaces

It is useful at times to be able to access some/all of the register space from multiple hosts.  A secondary uP interface will be added to generated decoder logic if the **secondary_decoder_interface** is specified.  Arbitration between primary and secondary interfaces is simple round-robin and currently atomic read-modify-write transactions are not supported on the uP interface protocols.  Options are available to specify a different base address seen by the secondary interface as well as limit access by the secondary interface to a specified address range (see [[here|Ordt-Control-Parameters#systemverilog-output-parameters]]).

[[images/sv_structure/sec_if.png]]

---
### Assist Engine as a secondary uP interface

If **secondary_decoder_interface = engine1** is specified, an assist state machine will be created on the secondary interface capable of generating a simple sequence of reads or writes.  Intent is to provide offload of the uP when performing tasks such as: writing a number of address locations to a particular value, scrubbing sram data (rmw), or polling to capture the max/min value of a particular register while the primary uP interface is busy with other tasks.  The engine has three primary modes: _read-only_, _write_only_, or _read-modify-write_, which is determined by the **\*_cfg_mode** input signal. A sequence of transactions of the specified type is initiated by setting the **\*_cntl_start** signal high.  The sequence can be terminated after a specified number of transactions, upon reading a specified value, or via the **\*_cntl_force_stop** signal.  An attempt to access an out of range address location or a returned nack from the decoder will also terminate the sequence. Other inputs... _tbd_. Assist engine inputs can be controlled by external RTL or connected to generated register ports (rdl describing compatible control and status registers is written to stdout and can be embedded in an input rdl file to simplify this process).  

[[images/sv_structure/sec_engine.png]]
