# Program Counter 

> Data doesn’t just have to represent numbers; it can represent the program itself.

> [!IMPORTANT]
>Each RISC-V assembly instruction is stored as machine code, i.e., bits. Each assembly instruction translates to a 32-bit machine instruction (in RV32I, our word size is 32 bits). 
>For example, the instruction slli x12 x10 0x10 translates to the bits 0x01051613.[2]. These 32-bit machine instructions then compose the machine code executable file.

> [!IMPORTANT]
> The Program Counter (PC) is effectively a pointer to memory and is a register named pc.
> The pc register is not one of the 32 registers numbered x0 to x31.
> It is a separate register that generally is not explicitly specified as a read/write destination for instructions.

![between Processor and main memory](https://notes.cs61c.org/_public/program-counter-311fe40ae5924abec82c8f87282546fc.png) 
> [!NOTE]
> The processor on the left consists of a control unit and a datapath.
> The memory sits on the right.
> Inside the datapath,we have our 32 registers and our PC, which is a register internal to the processor that holds the byte address of the next instruction to be executed.

The control unit uses the PC as follows:
  - Read the PC,
  - Fetch an instruction from memory,
  - Execute the instruction using the datapath, and
  - Update the PC to point to the next instruction.

> [!NOTE]
> Each RV32I instruction is one word wide, so consecutive instructions are located 4 bytes away from one another. 
> This design choice follows the simplicity of RISC-V by keeping pretty much everything to word-width (e.g., register width and memory access with lw and sw).
> `By default, the PC is incremented by 4 bytes, corresponding to the next sequential instruction.`

> [!IMPORTANT]
> Certain instructions will request that the PC be updated differently.
> These instructions are called `branches` and cause a completely new address to be loaded into the PC

type of register:
  - Argument Register for function calls: 
    from x10 to x17 -> from a0 to a7
  - zero -> x0

pseudo instruction: 
- short hand syntax for common assembly idioms
- `mv rd, rs` = `addi rd, rs, 0`
- `li rd, 19` = `addi rd, x0, 19` // load imidiate , not load from memory 
- `nop` = `addi x0, x0, 0` // this instruction will run in code frequently , that's when processor need to wait for something (e.g. data come from memory) 





