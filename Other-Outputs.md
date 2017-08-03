### XML

Specifying the **-xml** option on the command line will generate an xml description of the register set.  The xml format is unique to ordt. XML output options are [[here|Ordt-Control-Parameters#xml-output-parameters]].

### Text listing

Specifying the **-reglist** option on the command line will generate a text listing of all registers.  Note that the generated register listing is completely unrolled including replicated registers/register sets, so output can be quite large.  Several ordt control parameters effect the output listing:

**display_external_regs** (type= boolean, default=true): If true, external registers are included in output.

**show_reg_type** (type= boolean, default=true): If true, an internal/external indication will be shown for each reg. Inhibiting this indication can be helpful in some cases when diffing reglists generated from various inputs.

**match_instance** (type=string, default=null): If specified, output will only include registers with names containing the given string.

**show_fields** (type= boolean, default= false): If true, field info for each register will also be included in the output.

### Other outputs

Outputs to generate verilog, rtl, ralf, and json also exist in various states of completeness/usefulness.
