Ordt provides a mechanism to pass in parameters to specify various code generation options (eg, base address of a block in context of the chip).  Use of the _–parms_ command line option will specify an input file containing parameters to be used for code generation.   Multiple parameter files can be read using the –parms command line option multiple times.  In addition, parameters can be specified in-line in an rdl input file by enclosing in **<PARMS>**, **</PARMS>** tags.  An example parameters file is shown below (includes an example of each parameter).

**FIXME**
// global parameters
global {
	min_data_size = 32       		// base reg size
	base_address = 0x00000   		// block base address
	use_js_address_alignment = true 	// align per jspec rules
	suppress_alignment_warnings = true   // inhibit address alignment messages
	default_base_map_name = "zt"   	// default address map name 
}
 	
// jspec input parameters
input jspec {
root_regset_is_addrmap = false   // root component will made an addrmap?
	root_is_external_decode = true   // root=true becomes external_decode?	process_typedef = "hoc"          // process this typedef 
}

// rdl input parameters  
input rdl {
	process_component = " zt_fabio_switch_sopcf0"   // process this component
}

// systemverilog output parameters
output systemverilog {
	leaf_address_size = 40           // leaf address bits
	root_decoder_interface = leaf    // decoder interface (default|leaf|serial8)
	base_addr_is_parameter = false   // add base address parameter to top module
	module_tag = "_version1"         // tag to be added to generated module names
use_gated_logic_clock = true     // use separate gated clock for registers
	block_select_mode = external     // how is block select generated
	export_start_end = true          // create addr_start, addr_end outputs?
	always_generate_iwrap = false   	// always create interface wrapper module
	suppress_no_reset_warnings = true   // inhibit field no reset defined messages
	generate_child_addrmaps = true   // generate rtl for child address maps
}

// jspec output parameters
output jspec {
	root_regset_is_instanced = true  // instance the root?
	add_js_include = "include_file.js"  // add this include to jspec
}

// uvmregs output parameters
output uvmregs {
	is_mem_threshold = 512   // model as uvm_mem if reps exceed threshold
}

// rdl output parameters  
output rdl {
	root_component_is_instanced = false  // instance the root addrmap/regset? 
	output_jspec_attributes = true       // use attribute definitions from jspec
}

// reglist output parameters
output reglist {
	display_external_regs = true  	// include external regs in output?
	show_reg_type = false          	// show int/ext type for each reg?
	match_instance = "obuf"         	// show only regs with matching names
	show_fields = true              	// show field info for each reg
}

## Global parameters
**min_data_size** (type=int, default=32):  minimum register width of this block in bits.  Defines the minimum register size and minimum sized read/write transaction possible from the leaf.

**base_address** (type=address, default=0x0):  base address whose upper bits will be used to determine if the address sent to the rdl generated decoder is valid.  A compare with this address will generate the accept/reject signals returned to the leaf (unlike the jspec generated code, an address matching the base address but not matching a decoder address will NOT generate reject to the leaf - rdl generated code will generate accept and return a nack in this case).  The base address will also be passed to the generated uvm model.

**use_js_address_alignment** (type=boolean, default=true):  align addresses per jspec register and register_set rules.
suppress_alignment_warnings (type= boolean, default=false):  inhibit register/regfile base address alignment warning messages.

**default_base_map_name** (type= string, default=’default name’):  default address map name to be used in cases where no root address map instance name is specified (replaces 'default_name' in these cases).

## Jspec input parameters
**root_regset_is_addrmap** (type=boolean, default=false): if true, the root jspec register_set being read will be considered to be an rdl addrmap, rather than a regfile.  This parameter will be ignored if multiple process_typedef parameters are specified.

**root_is_external_decode** (type=boolean, default=false): if true, root=true jspec property assignments will be converted to the jrdl external_decode property for the specified component.  This will cause jrdl decoder address checks to be inhibited and will result in the external_decode keyword being added to instance statements in generated rdl.  As the root keyword has been deprecated in the latest jspec version, it is likely this parameter will also be deprecated/modified in future jrdl versions. 

**process_typedef** (type=string, default=null): Jrdl assumes an instanced root level in jspec input files by default.  If only specific typedefs are needed from the input jspec file, this parameter will indicate a root level typedef to be processed by ordt.  Multiple process_typedef statements can be provided to convert several jspec typedefs to rdl.  Use of multiple process_typedef parameters is not intended for generation of jrdl output types other than rdl.

## Rdl input parameters
**process_component** (type=string, default= null):  Similar to the process_typedef property for jspec, allows only rdl components having the specified name to be processed.

## Systemverilog output parameters
**leaf_address_size** (type=int, default=40): number of bits in the address sent from leaf to rdl generated Verilog

**root_decoder_interface** (type=(default|leaf|serial8), default=leaf):  specifies the pio interface of the generated root decoder module.  By default, the generated interface connects to a version 5 pio leaf module.  The default mode generates a generic read/write interface that is compatible with the external(DEFAULT) interface that can be specified on a parent decoder.  The serial8 mode generates a narrow 8bit data interface that is compatible with the external(SERIAL8_Dn) interface that can be specified on a parent decoder.  

**root_has_leaf_interface** (type=boolean, default=true):  If true, sets the root decoder interface to leaf.  This parameter is DEPRECATED – use the root_decoder_interface property. 

**base_addr_is_parameter** (type=boolean, default=false): if true, a parameter controlling block base address will be added to leaf-interfacing root modules. 
   
**module_tag** (type=string, default=null): if specified, the module tag will be appended to base module names.  Typically this is used to create different macro configuration rtl from a single rdl specification. 

**use_gated_logic_clock** (type=boolean, default=false): if true, a separate clock input (gclk) will be added to generated modules providing gated clock control of register logic.  Generated decode modules will still use the ungated clock input (uclk) and will also provide a clock enable output that is activated upon module access and can be used to control an external clock gate for gclk.    

**block_select_mode** (type=(internal|external|always), default=external): if internal, block select indication will be generated inside the decode module, and output via a module IO.  If external, one or more block select inputs will be added to pio module IO and ORed within the decoder to gate valid transactions.  The number of block_select inputs will correspond to the number of addr_start/addr_end pairs generated.  If always is specified, no block_select IO will be created and all transactions to the decoder will be assumed to be valid.  This parameter only applies to modules that interface to the leaf.
 
**export_start_end** (type=boolean, default=false): if true, addr_start|addr_end outputs will be generated for connection to the leaf block (non-macro blocks).  If no external_decode structures are specified, a single start/end pair will be created.  This parameter only applies to modules that interface to the leaf.
   
**always_generate_iwrap** (type= boolean, default= false):  By default a wrapper module creating systemverilog interface encapsulations will only be created if the use_new_interface or use_interface properties are specified in rdl.  Setting this property true will always create the interface wrapper module. 

**suppress_no_reset_warnings** (type= boolean, default= false):  inhibit warning messages for fields that have no reset value assigned.

**generate_child_addrmaps** (type= boolean, default= false):  If true, systemverilog modules will be generated for all addrmaps specified in the rdl hierarchy, even those in external regions.  If false, only the root module containing decoder/logic rtl will be created.  Child adddrmaps in an external(BBV5_16) region will be generated with pio interface type of leaf to facilitate connection of child modules via a pio ring.  Child addrmaps in an external(SERIAL8_Dn) region will be generated with pio interface type of serial8 to allow direct connection of cascaded maps.  Child addrmaps without an external designation or in an external(DEFAULT) region will be generated with pio interface type of default to allow direct connection of cascaded maps.

## Jspec output parameters
**root_regset_is_instanced** (type=boolean, default=true): if false, the root jspec register_set will be output as a typedef. 

**external_decode_is_root** (type=boolean, default=true): if true, regfiles tagged as external_decode will have root=true property assignment added to jspec output. 

**add_js_include** (type=string, default=null): if specified, a #include of the given file will be added to jspec output. Multiple add_js_includes are allowed.

## Rdl output parameters
**root_component_is_instanced** (type=boolean, default=true): if false, the root rdl component will be output as an un-instanced definition. 

**output_jspec_attributes** (type=boolean, default=false): if true, jspec-specified attributes will be output as rdl js_attributes properties.  This allows jspec attributes to be retained in a js->rdl->js conversion. 

## Uvmregs output parameters
**is_mem_threshold** (type=int, default=8k):  If specified, will cause registers replicated more than the specified number of times to be modeled as uvm_vregs and uvm_mem to conserve simulation runtime memory.

## Register list output parameters
**display_external_regs** (type= boolean, default=true):  If true, external registers are included in output.

**show_reg_type** (type= boolean, default=true):  If true, an internal/external indication will be shown for each reg.  Inhibiting this indication can be helpful in some cases when diffing reglists generated from various inputs. 

**match_instance** (type=string, default=null):  If specified, output will only include registers with names containing the given string. 

**show_fields** (type= boolean, default= false):  If true,  field info for each register will also be included in the output.
