# branch instructions

> [!NOTE] Branch instructions
> branch instructions in RISC-V support decision making  
> by changing the order of instructions execution 

## `beq`
- `beq, reg1, reg2, L1`
  - mean go to statement labeled `L1`
    if (value in `reg1`) == (value in `reg2`) 
  - else, go to next instructions

## type of branches
- `beq` // branch if equal
- `bne` // branch if not equal
- `blt` // branch if less than 
- `bge` // branch if grater than or equal 
- `bltu`,`bgeu` // for unsigned version 
- `j` unconditional branch // usage: `j Labeled` -> always  jump to Labeled

> [!IMPORTANT] logical conversion from C to RISC-V
> when to convert unconditional statement from c to RISC-V the logic will be opisite
> e.g. if (i == j) -> bne x13, x14, Exit


> [!TIP] What are labels?
> Labels are identifiers to specific lines of code (in C) or assembly instructions (in RISC-V). 
> Labels do not themselves define a line of code, though they must have unique names. 
> In assembly, labels are associated with specific instruction addresses. 
> They are then used by the assembler to translate branch and jump instructions into their machine code counterparts.

![Branch Example](/home/AboMalik/Pictures/screenshot-1796277022.png) 


