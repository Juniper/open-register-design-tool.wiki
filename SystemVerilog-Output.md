* [[SystemVerilog output structure|SystemVerilog-Output#systemverilog-output-structure]]  
  * [[External registers and decoder hierarchy|Options-affecting-RTL-structure]]  
  * [[Decoder interface types|Decoder-and-child-region-interface-options]]
    * [[Example rdl showing use of different decoder interfaces|Hierarchical-decoder-example]]  
    * [[Decoder interface IO descriptions|SystemVerilog-IO-Descriptions#systemverilog-processor-io]]  
      * [[Parallel|SystemVerilog-IO-Descriptions#parallel-processor-interface]] interface  
      * [[Leaf|SystemVerilog-IO-Descriptions#leaf-processor-interface]] interface  
      * [[8 bit serial|SystemVerilog-IO-Descriptions#8-bit-serial-interface]] interface  
      * ([[8|SystemVerilog-Output#8-bit-ring-interface]]/[[16|SystemVerilog-IO-Descriptions#16-bit-ring-interface]]/[[32|SystemVerilog-Output#32-bit-ring-interface]]) bit ring interfaces
  * [[Secondary uP interfaces|Decoder-and-child-region-interface-options#secondary-up-interfaces]]  
  * [[Wrapper module/Interface encapsulation|SystemVerilog-Output#optional-wrapper-module]]  
  * [[Hardware side IO descriptions|SystemVerilog-IO-Descriptions#systemverilog-internal-logic-io]]
  * [[Coverage info in SystemVerilog output|SystemVerilog-Output#coverage-info-in-systemverilog-output]]
  * [[Using a gated clock for register logic|SystemVerilog-Output#using-a-gated-logic-clock]]
  * [[SystemVerilog output control parameters|Ordt-Control-Parameters#systemverilog-output-parameters]]  

---
### SystemVerilog output structure

Ordt generates a module named _\<name\>\_pio_ for each addrmap specified in RDL.   Within _\<name\>\_pio_ two submodules are created: _\<name\>\_jrdl_decode_ and  _\<name\>\_jrdl_logic_ which contain the address decode and register logic, respectively.   
[[images/ordt_sv_blocks.png]]

Nested addrmaps will result in cascaded _\<name\>\_pio_ modules.  More information on generated RTL structure can be found [[here|Options-affecting-RTL-structure]].
   
---
### Optional wrapper module

If **use_interface**, **use_struct**, **use_new_interface**, or **use_new_struct** properties are specified in rdl, a systemverilog wrapper module _\<name\>\_pio\_iwrap_ will be created to provide interface encapsulated IO. The **wrapper_info** systemverilog output parameter will also cause the wrapper module to be created using the specified IO transforms.  See [[here|Using-SystemRDL-input#use_new_interface-and-use_interface-properties-added]] for additional information.   

[[images/ordt_iwrap.png]]
   
---
### Coverage info in SystemVerilog output

Ordt can embed coverpoints for field data using the [[rtl_coverage|Using-SystemRDL-input#rtl_coverage-property-added]] rdl property or for basic counter/interrupt input signals using the [[include_default_coverage|Ordt-Control-Parameters#systemverilog-output-parameters]] control parameter. 

---
### Using a gated logic clock

By default, ordt will provide a single clock input (clk) that drives all sequential logic in the generated RTL.  If the **use_gated_logic_clock** control parameter is specified, a separate clock input (gclk) will be added to generated modules providing gated clock control of register logic. Generated decode modules will still use the ungated clock input (uclk) and will also provide a clock enable output that is activated upon module access by the uP and can be used to control an external clock gate. Note that control of gated clock logic in any address regions specified as external must be handled by the designer so that responses are generated correctly.

The **gated_logic_access_delay** access parameter can be used to delay start of transactions internal to the decoder by the specified number of clock cycles. Intent of this delay is to allow gated clocks from the external clock gate controlled by the decoder enable to stabilize before accessing register logic.

[[images/sv_structure/clock_gate.png]]