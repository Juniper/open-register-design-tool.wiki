###Decoder and child region interface options
[[images/sv_structure/if_types.png]]

Example rdl showing use of different decoder interfaces is [[here|Hierarchical-decoder-example]].

---
###Secondary uP interfaces

It is useful at times to be able to access some/all of the register space from multiple hosts.  A secondary uP interface will be added to generated decoder logic if the **secondary_decoder_interface** is specified.  Arbitration between primary and secondary interfaces is simple round-robin and currently atomic read-modify-write transactions are not supported on the uP interface protocols.  Options are available to specify a different base address seen by the secondary interface as well as limit access by the secondary interface to a specified address range (see [[here|Ordt-Control-Parameters#systemverilog-output-parameters]]).

[[images/sv_structure/sec_if.png]]
