**APV Development Project**

The software/firmware part of the project is currently based on : 
  
  - software/prototyping : Visual Studio 2012
  - firmware             : Rowley Crossworks 3.7

Both activities are written in 'C' but later on C++ may also be used in software and firmware, assembler for some firmware

The current hardware target is Arduino Due

The code is "bare-metal" : 84MHz is not a lot of processing power, better spent on functionality than supporting an RTOS or 
still less Embedded Linux (if it would fit in the MCU footprint). Not planning to support TCP/IP, a web server or USB.

I am agnostic as to the pros and cons of using/not using an RTOS (other than the RTOS processing overhead). Using an RTOS :  
PROS
 - task instantiation methods are provided for you
 - inter-task communications methods are provided for you
 - (usually) a choice of scheduling methods is available e.g. co-operative, round-robin, pre-emptive etc.,.
 - memory-management methods are provided for you
 - can speed up project development
 - often comes with pre-written integration layer for third-party components (sometimes this even works ;-) )
 - I actually like FreeRTOS!

CONS

 - methods are "as-is", may or not be a good fit for the problem/mind-set at hand
 - solution is (necessarily ?) sub-optimal for robustness and generality reasons
 - RTOS scheduling comes with it's own problems in synchronicity and event sequencing without very careful application 
   design (usually omitted but paid for at the bug-fixing stage!)
 - may involve license fees

APV is basically "hand-crafted", the basic mechanism is a background spin-loop with a "mosaic" scheduling method. At the 
moment the spin period is 1ms. Additionally a faster interrupt is used to derive a period timer for short elapsed timing. 
Hardware is driven directly with asynchronous event servicing (e.g. serial UART) via interrupt service routines. Super-
critical hardware timing will be resolved using a combination of ISRs and DMA.

Although the basic philosophy is "hand-crafting" the design is very modular. For instance communications messaging is strictly layered as hardware <-> framing/de-framing <-> application. Function/task/process communication is mainly data-driven using pools of message buffers instantiated by a common ring-buffer mechanism and common message structure. Both are interrupt-protected.