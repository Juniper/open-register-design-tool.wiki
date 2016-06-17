The Ordt tool supports an implementation of the SystemRDL v1.0 Register Description Language for describing and generating registers.   Rdl allows complex register structures such as counters and interrupt schemes to be described.  Information on SystemRDL can be found at [[http://accellera.org/downloads/standards/systemrdl]].

## Ordt differences from the SystemRDL 1.0 standard

### SystemRDL features not implemented

Several SystemRDL features are not implemented in the current version Ordt.  These include:

* Selection of addressing modes (**compact**, **regalign**, **fullalign**).  Ordt addresses are generated in **fullalign** mode (registers/regfiles aligned on next 2^n byte boundary of their size) which is consistent with Jspec.   **regalign** mode can optionally be enabled by setting the global **use_js_address_alignment** parameter to false.  However, it is recommended that the default **fullalign** mode be used where possible as some output formats (jspec, xml) assume use of fullalign addresses.

* Selection of endianness/bit order.  **littleendian** and **lsb0** modes are assumed.
  
* User defined properties

* Perl and verilog RDL preprocessors as defined by SystemRDL

### Unimplemented SystemRDL Keywords
The following SystemRDL keywords are not currently supported by Ordt:

     arbiter          swwe         swwel        swmod         swacc
     sharedextbus     errextbus    littleendian bigendian     rsvdset
     rsvdsetX         bridge       shared       msb0          lsb0
     sync             async        internal     alignment     accesswidth
     addressing       clock	

### Ordt Extensions to the SystemRDL 1.0 standard
Ordt includes the following extensions/changes to SystemRDL v1.0:

* Field wildcards are allowed in dynamic assignments. 

For example, the wildcard below will set the **hw** property to rw for all fields in register status:
 
     int_status_reg status;
     status.*->hw = rw;

The wildcard below will set the **enable** property of each field in interrupt register status to the same-named field in register enable_reg:

     status.*->enable = enable_reg.*;   

Note: Use of field wildcards assumes field names and bit widths are appropriate for the specified assignment  

* The register **category** and field **sub_category** properties are added for jspec flow compatibility.  Settings for these properties will be passed to jspec, xml, and uvm model outputs, but will have no effect on generated RTL. 

* The **js_attributes** property is added to insure jspec attribute setting are preserved when converting between rdl and jspec (as can occur multiple times in an automated flow).  **js_attributes** string values set in rdl will be passed along to generated jspec output as-is, but will have no effect on other generated outputs, including RTL.  If **js_attributes** is defined for a register, this will override automatic calculation of jspec attributes settings from other rdl properties.

* Interrupt modifiers are allowed to be used in lhs of property assignments.

For example, the following code sets **nonsticky** **intr** properties on register poll:

     int_status_reg  poll;
     poll.*->intr = true;
     poll.*->nonsticky = true;    

* The root **addrmap** in a SystemRDL file must be explicitly instanced

For example,

     addrmap ea_fi {
         ea_fi_common com @0x0;
         ea_fi_stats stats @0x2000;
         ea_fi_inp inp @0x100000;
         ea_fi_rdr rdr @0x300000;
         ea_fi_psv psv @0x400000;
     } ea_fi;    // <--- need an instanced addrmap at root for RTL generation

* Ordt supports escaped instance and component names to allow use of rdl reserved keywords

For example:

     reg \enable;

* Ordt adds an address shift operator (**>>**) to allow creation of gaps in the address space.

For example, the code below will create a 4 Byte gap between registers foo and bar:

     reg foo;
     reg bar >>0x4;

* The **uvmreg_is_mem** property is added to designate that a replicated register should be modeled as a uvm_mem in uvm output to reduce memory footprint.  If so designated, the register will be modeled as a uvm_mem with replicated virtual registers rather than multiple uvm_regs.

* The field **maskintrbits** property is added to allow an alternate interrupt field behavior when masking/enabling fields.  Specifying **maskintrbits** on an **intr** field with an **enable** or **mask** specified, will cause the enable/mask to modify the value of the field rather than just masking the output intr signal for the register.  This feature has use when capturing info that an interrupt has occurred more than once.  Note that since the field value is modified by **maskintrbits**, a halt output specified for this field will also be affected. 

For example, the code below with 3 interrupt registers (all 3 intr input signals assumed to driven by the same net) will cause reg1, reg2, and reg3 intr_field to be set on the first, second, and third active cycle of the intr input.  Clearing the intr_field bit in reg1 will cause the bit to be cleared in the other 2 registers also.
        
	reg intr_reg {
           default reset = 0;
           field { sw=rw; hw=na; intr; woclr; } intr_field;
	};
	    
	intr_reg intr_reg1 @0x100;

	intr_reg intr_reg2 @0x200;
	intr_reg2.intr_field ->enable = intr_reg1.intr_field;
	intr_reg2.intr_field ->maskintrbits = true;

	intr_reg intr_reg3 @0x300;
	intr_reg3.intr_field ->enable = intr_reg2.intr_field;
	intr_reg3.intr_field ->maskintrbits = true;

* The **use_new_interface** and **use_interface** properties are added to allow encapsulation of generated field systemverilog IO signals within systemverilog interfaces.   These properties can be applied to regfile, reg, or field components or instances – if either is specified within rdl input, systemverilog output will include a module named _<name>_pio_iwrap_  that wraps the generated <name>_pio  module and converts all field IO signals within the specified hierarchy to an interface that may be accessed externally.  **use_new_interface** will create an interface definition using the rdl instance hierarchy to create the interface name and include the definition to systemverilog output.  Alternately, **use_new_interface**=<intf_name> can be specified to enable use of externally defined interfaces – in this case, no interface definition will be created and the specified <intf_name> will be used in the  <name>_pio_iwrap module.

* The **satoutput** counter field property is added to control generation of saturation output signals when the **incrsaturate** or **decrsaturate** options are specified.  By default no output indication is generated for a saturating counter. 

* The **external_decode** keyword is added to identify external address regions that are not accessible by the ordt generated decoder (ie, the address region will be a hole in the generated decoder map)

* external interface type support is added to allow a variety of rtl connectivity options for external register regions,   The type is specified using syntax **external(TYPE)** where currently allowed values of type are:

**DEFAULT** – parallel data read/write interface

**BBV5_16** – interface to pio version 5 backbone root module supporting 16b data rings

**SRAM** – simplified interface supporting only a single data width and contiguous addresses

**SERIAL8_D**n – 8bit serial data interface

**RING16_D**n – 16bit serial ring interface

The following table shows a comparison of external interface type features:
[[images/ordt_ext_type_table.png]]
