TBD...

Download Ordt.jar
Ordt requires Java version 1.7 or higher.  

## Command Syntax

Commands below assume alias **ordt** is created for **java -jar Ordt.jar**

**Usage (ordt with no args):** FIXME!

     Ordt (version 151006.01) usage: ordt [options] <input_rdl_or_jspec_file>
     Options:
        -parms <input_parms_filename>
            <input_parms_filename> will be used to set ordt control parameters. The -parms
            option may be specified multiple times to include multiple parameter files.
        -systemverilog <output_name>
            if <output name> ends with '/', <output_name> will be a directory where multiple 
            systemverilog output files will be written.  Otherwise <output_name> will be a
            file containing systemverilog output for all generated modules.
        -jspec <filename>
            <filename> will be created containing jspec output
        -reglist <filename>
            <filename> will be created containing a text listing of accessible registers
        -rdl <filename>
            <filename> will be created containing rdl output
        -uvmregs <filename>
            <filename> will be created containing UVM register classes
        -uvmregspkg <filename>
            <filename> will be created containing package of jrdl extended UVM classes
        -xml <filename>
            <filename> will be created containing xml output

## Examples
**Create register rtl and uvm model from rdl input:**
> ordt -systemverilog rtlout.sv –uvmregs uvmout.sv –uvmregspkg uvmpkg.sv simple.rdl

**Convert jspec to rdl:**
> ordt -rdl rdlout.rdl simple.js

**Create text register list and xml document from rdl input:**
> ordt -reglist reglist.txt –xml reginfo.xml simple.rdl
