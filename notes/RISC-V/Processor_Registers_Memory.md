# Elements of Architecture
instruction set of particular architecture : 
- is a set instruction that this architecture can execute 
- it's represented by it's assembly language  
- each line of assembly code represent one instruction for computer, and computer has going to execute it
- ==ISA determines how each instruction is encoded in bits==

> [!NOTE]
>The ISA is the interface between hardware and software. Software written for an ISA will run on any processor that implements it, 
> ==no matter how that processor is built internally. This separates two ideas:==
  > Architecture (ISA): what the CPU can do, visible to programmers and compilers
  > Microarchitecture: how it does it internally (pipeline depth, caches, branch prediction)
> For example, Intel and AMD CPUs have very different internal designs, but both implement x86-64, so the same program runs on both.

## Registers
- unlike higher lever language there is no variables in Assembly, it have ==registers==
- in general assembly operand(معاملات)
- ==registers== is a hard objects that are in core of porcessor 
- there limited number of registers 
- small is faster ,but too small is bad
- in `RISC-V` there are 32 registers, and each is 32-bit (4-byte) wide, total = 128-bits 
  - in `RISC-V` 32-bits called word  
- registers are numbered from 0 to 31
  - each one referred as `x0`-`x31` 
  - `x0` is a special register is equal 0 only we can assign it with other value
  - so we have 31 registers we can assign 
- registers has no type 
  - the instruction determines how registers contents treated 
> [!IMPORTANT]
> each line of assembly language contains at ==most== one instruction

## Data Transfer Instruction 
![Memory Hierarchy](https://notes.cs61c.org/build/3-memory-hierarchy-b512b3e1bf7ba077440ff5e940bad780.png) 

- Physics dictates that smaller is faster
- ==A given architecture (e.g. RISC-V) supports a given instruction set, i.e., set of instructions we can use for that architecture.==



