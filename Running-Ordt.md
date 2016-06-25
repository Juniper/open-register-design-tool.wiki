Download Ordt.jar from the [release area](https://github.com/Juniper/open-register-design-tool/releases) or create a runnable jar from source.

Running **ordt** requires Java version 1.7 or higher.  

## Command Syntax

Commands below assume the alias **ordt** is created for **java -jar Ordt.jar**

**Usage:**

     Open Register Design Tool (version 160616.02) usage: ordt [options] <input_rdl_or_jspec_file>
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
            <filename> will be created containing package of ordt extended UVM classes
        -xml <filename>
            <filename> will be created containing xml output

## Examples
**Create register rtl and uvm model from rdl input:**
> ordt -systemverilog rtlout.sv –uvmregs uvmout.sv –uvmregspkg uvmpkg.sv simple.rdl

**Create register rtl from rdl input using a parameter file:**
> ordt -systemverilog rtlout.sv –parms ordt.parms simple.rdl

**Convert jspec to rdl:**
> ordt -rdl rdlout.rdl simple.js

**Create text register list and xml document from rdl input:**
> ordt -reglist reglist.txt –xml reginfo.xml simple.rdl
