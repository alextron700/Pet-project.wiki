Why did I try writing a programming language? I had a lot of time on my hands, and not a lot to do with it. So alongside this, I developed revolt. An assembly-like programming language I wrote in C++. You can find it on my Github. Revolt emulates a fictional 32-bit processor, and the programs you write are assembly programs running on said CPU.
FEATURES:
- CALL STACK
- SIMULATED MEMORY
- ASSEMBLY-STYLE SYNTAX
- BASIC SIMD 
- BUILT-IN FP32 

On windows, you can write assembly programs in a text file, and use visual studio developer console to make it run that. At the time, I hadn't figured out how to do file input/output properly, so this is my best attempt. Though, be wary, the parser is very fragile, primitive, and rigid. 
You can interact with the console with memory addresses 0 to 2:

- MEMADDR 0: CONSOLE OUT
- MEMADDR 1: CONSOLE IN 
- MEMADDR 2: CONTROL WORD 

MEMADDR 3 has an timer interrupt. 

oh yeah, and there are no bytes, only 32-bit words. (it operates as though every memory address refers to a full four-byte 32-bit value.), giving it access to 16 gigabytes of memory space. in that same repository is a barebones C compiler and label resolver, so you can write C programs. 
Have fun. 