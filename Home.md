**APV Development Project**

The software/firmware part of the project is currently based on : 
  
  - software/prototyping : Visual Studio 2012
  - firmware             : Rowley Crossworks 3.7

Both activities are written in 'C' but later on C++ may also be used in software and firmware, assembler for some firmware

The current hardware target is Arduino Due

The code is "bare-metal" : 84MHz is not a lot of processing power, better spent on functionality than supporting an RTOS or 
still less Embedded Linux (if it would fit in the MCU footprint). Not planning to support TCP/IP, a web server or USB.