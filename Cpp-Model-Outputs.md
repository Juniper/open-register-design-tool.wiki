### C++ models

Ordt supports generation of two different C++ model types.  The first (using the **-cppmod** command line option) is a representation of the register storage that can be accessed externally via an read/write address-data api and internally by direct access of field variables.  The second (using the **-cppdrvmod** command line option) models the external view of the register storage as seen from a driver and provides an api to convert a string register path string into an address.

Specifying the **-cppmod** option on the command line will generate a C++ register model representing the device.  Register information is accessible via a processor-like read/write api specifying an address and data as appropriate, as well as by directly accessing register field variables.  A register-level mutex is supported to allow management of concurrent access from the write api (automatic lock/unlock on write) and field modifications (manual register lock required to modify).  Compile and basic functionality of the generated C++ model has been confirmed using clang, but extensive testing has not occurred.

TBD
