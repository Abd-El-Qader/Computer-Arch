[CalleR]: the calling function
[CalleE]: the function being called 
> [!NOTE] Six Fundamental Steps to Procedure Calls
> [Caller] Set up arguments. Put arguments in registers.
> [Caller] Transfer control to procedure. Use `jal` (jump-and-link) instruction: `jal ra fnLabel` (set the address next instruction to register `ra` then go to `fnLabel` Label)
> [Callee] Prologue. Acquire (local) storage resources: stack space (e.g., push a frame on the stack), save register values, etc.
> [Callee] Perform the desired task.
> [Callee] Epilogue. Put the return value in a place where the caller can access it, restore register values, and release local storage on stack (e.g., pop frame off the stack).
> [Callee] Epilogue: Return control to point of origin. Use the `jr` instruction: `jr ra` , (it will go instruction that in `ra` line)

> [!TIP]
>  The RISC-V manual refers to procedure calls and returns,
>  whereas C refers to function calls and returns

> The stack grows downward.
> The **stack pointer** `sp` points to the top of the stack, i.e., the address of the current stack frame.
> `sp` in RISC-V is `x2`
> convention is grow stack down from high to low address 
>   - push decrement `sp`, pop increment `sp`

> [!TIP] review in important registers
> `sp` stack pointer , in RISC-V is `x2`
> `ra` return address , in RISC-V is `x1`
> `zeor` it's store 0 only , in RISC-V is `x0`
> `PC` it's store the address of the next instruction, in RISC-V it's sperated register and  don't belong to any 32 registers 
