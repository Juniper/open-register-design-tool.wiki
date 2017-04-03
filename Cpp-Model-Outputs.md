### C++ models

Ordt supports generation of two different C++ model types.  The first (using the **-cppmod** command line option) is a representation of the register storage that can be accessed externally via an read/write address-data api and internally by direct access of field variables.  The second (using the **-cppdrvmod** command line option) models the external view of the register storage as seen from a driver and provides an api to convert a string register path string into an address.

***

Specifying the **-cppmod** option on the command line will generate a C++ register model representing the device and write hpp and cpp files to the specified directory.  Register information is accessible via a processor-like read/write api specifying an address and data as appropriate, as well as by directly accessing register field variables.  A register-level mutex is supported to allow management of concurrent access from the write api (automatic lock/unlock on write) and field modifications (manual register lock required to modify).  

An example Makefile for building a basic test (main.cpp) using clang is shown below...

     objects = main.o ordt_pio.o ordt_pio_common.o
     
     ccomp = clang++ -c -Wall -std=c++11 -stdlib=libc++
     
     runtest : $(objects) 
     	clang++ -stdlib=libc++ -o runtest $(objects) 
     
     main.o : main.cpp ordt_pio.hpp ordt_pio_common.hpp
     	$(ccomp) main.cpp
     
     ordt_pio.o : ordt_pio.cpp ordt_pio.hpp ordt_pio_common.hpp
     	$(ccomp) -D ORDT_PIO_VERBOSE ordt_pio.cpp
     
     ordt_pio_common.o : ordt_pio_common.cpp ordt_pio_common.hpp
     	$(ccomp) ordt_pio_common.cpp
     
     clean :
     	rm runtest $(objects) 

The main.cpp file showing simple model access...

     // main.cpp
     #include <iostream>
     #include "ordt_pio_common.hpp"  // common classes
     #include "ordt_pio.hpp"  // defines model classes
     
     int main()
     {
       // --- use of ordt_data for storing wide fields (vector of uint32_t) 
       ordt_data a;    // new empty data object  
       std::cout << "size=" << std::hex << a.size() << ", is empty=" << a.empty() << '\n';
       a.push_back(20);  // update high order word 
       std::cout << "size=" << a.size() << ", is empty=" << a.empty() << '\n';
     
       ordt_data b(4, 0x22); // define data using word count and value
       std::cout << "size=" << b.size() << ", is empty=" << b.empty() << ", b=" << b.to_string() << '\n';
       b[2] = 0xff; // update a word
       std::cout << "size=" << b.size() << ", is empty=" << b.empty() << ", b[3]=" << b[3]  << ", b[2]=" << b[2] << ", b[1]=" << b[1]  << ", b[0]=" << b[0] << '\n';
       int newdat = 0xf;
       b.set_slice(20,64,newdat);  // example of setting a slice value at bit location/width
       std::cout << "size=" << b.size() << ", is empty=" << b.empty() << ", b[3]=" << b[3]  << ", b[2]=" << b[2] << ", b[1]=" << b[1]  << ", b[0]=" << b[0] << '\n';
     
       // -- get slices of various types
       uint_fast8_t small_field = 0;
       b.get_slice(96, 4, small_field);
       int outp = 0;
       outp = outp + small_field;
       std::cout << "b.get_slice(96, 4, small_field):" << small_field << ", outp=" << outp << '\n';
     
       uint32_t uint32_field = 0;
       b.get_slice(96, 4, uint32_field);
       std::cout << "b.get_slice(96, 4, uint32_field):" << uint32_field << '\n';
     
       uint64_t med_field = 0;
       b.get_slice(20, 64, med_field);
       std::cout << "b.get_slice(20, 64, med_field):" << med_field << '\n';
     
       // --- copy data to c
       ordt_data c(b);
       std::cout << "size=" << c.size() << ", is empty=" << c.empty() << ", c[3]=" << c[3]  << ", c[2]=" << c[2] << ", c[1]=" << c[1]  << ", c[0]=" << c[0] << '\n';
          
       // --- accessing model using read/write api
     
       ordt_root root; // root node of model
       ordt_data rdata; // read data return type
       int rc = 0;
     
       // --- read a register at specified address returning data in rdata
       std::cout << "----------- root.read(0x5008, rdata):" << '\n';
       rc=root.read(0x5008, rdata);
       std::cout << "rc=" << rc << ", size=" << rdata.size() << ", rdata=" << rdata.to_string() << '\n';
     
       // --- write a register at specified address with data in wdata
       std::cout << "----------- root.write(0x5008, 0xffff):" << '\n';
       ordt_data wdata(1, 0xffffffff);
       rc=root.write(0x5008, wdata);
       std::cout << "rc=" << rc << '\n';
     
       std::cout << "----------- root.read(0x5008, rdata):" << '\n';
       rc=root.read(0x5008, rdata);
       std::cout << "rc=" << rc << ", size=" << rdata.size() << ", rdata=" << rdata.to_string() << '\n';
     
       return 0;
     }

***

Specifying the **-cppdrvmod** option on the command line... TBD
The **-overlay** command line option can be used to overlay multiple input files in a single driver model with each accessible by tag/id.  The overlay option is intended to cover multiple versions of a register space in a single model (overlay option is currently only active when **-cppdrvmod** output is specified).
