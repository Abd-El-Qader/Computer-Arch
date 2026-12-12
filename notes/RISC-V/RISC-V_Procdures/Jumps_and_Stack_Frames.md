![calling-function in RISC-V](/home/AboMalik/Pictures/screenshot-1796559094.png) 

# when running C Program , there are three important memory area allocated: 
  - Static: Variable can be declared once per program, cases to exit only after execution finish 
  - Heap: Variable declared dynamically via `malloc`  
  - Stack: Space to be used by producer during execution; this is we can save register values


![memory parts](/home/AboMalik/Pictures/screenshot-1796561310.png) 

Heap called as Dynamic Data also

> [!TIP]
> Use the register named ra (actually register number x1) with the following instructions:

> [!NOTE]
> Actually only tow instruction
> `jal rd, Label` jump and link
> `jalr rd, rs, imm` jump and link register 

> [!NOTE]
> `j` ans `jr` and ret are pseudoinstructions
> `j` : `jal x0, Label`

> [!NOTE]
>“save the return address” means to save the address of the next instruction, PC + 4, into the named register ra.
>“Jump to an address” means to update the PC so that on the next cycle, the computer executes a different, out-of-order instruction.

![unconditional jumps](/home/AboMalik/Pictures/screenshot-1796567638.png) 



