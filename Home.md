Welcome to the CEngine16 wiki!

FPGAs are popular as accelerators because of computation speed, but require FPGA reconfiguration(painful and time consuming) to change the algorithm.

Embedded soft CPUs on FPGAs are slow and take a lot of resources so are not suited for accelerators.

CEngine is programmable by loading memory unlike an accelerator and general purpose C , rather than just a computational algorithm accelerator.  Also fast because of using less cycles than a CPU.

C statements are executed using a micro program similar to a CPU that uses micro program to execute native instructions.
  
Assignment expression operands default to unsigned integers that are kept in a dual port local memory and operators are used in control words.  
