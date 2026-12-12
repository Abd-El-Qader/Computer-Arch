from the following code C:
```C
// assume non-negative numbers
int factorial(int n) {
  if (n == 1) return 1;
  int a = n*factorial(n-1);
  return a;
}

```
If we did not store anything to the stack, what might go wrong when we try to call factorial(2) using the factorial declaration above?

1. first `factorial(2)` will prepare for callee `factorial(1)` and assign `a0` with 1
2. then transfer control to caller to `factorial(1)` by executing `jal ra factorial`  
3. `factorial(1)` finish it's task and return control to `factorial(2)`
4. At this point, factorial(2) has regained control and expects that a0 has the return value from factorial(1).
5. Next, factorial(2) wants to multiply this return value by its own argument, 2. Unfortunately, at this point, register a0 has been overwritten!(if we don't store `a0` first)

> [!TIP]
> A procedure can both be a caller and a callee! When a procedure is in control, it has access to all registers. What calling convention implies is a two-way contract:
> 1. Caller expectation: When the callee returns from executing, the caller should expect that volatile registers may have changed, but saved registers are unchanged.
> 2. Callee expectation: The callee can change values in saved registers, but it must restore original values before returning. The callee can change values in temporary registers without restoring values.

> `Caller-saved volatile registers`. The caller is responsible for saving these register values for itself before calling a callee. After the callee returns, the caller can then restore these values if needed.
> volatile -> متقلب

> `Callee-saved saved registers`. The callee is responsible for saving and restoring these register values. These two steps are often performed in the prologue and epilogue, respectively. 
 

> [!NOTE]
> Out of scope: gp (global pointer, used to store a reference to the heap) and tp (thread pointer, used to store separate stacks for threads). Consider these registers “off
> limits”–using them violates register conventions!

# Example in Recursive Call
convert the following code C to RISC-V :
```c
int foo(int i) {
  if (i == 0) return 0;
  int a = i + foo(i-1);
  return a;
}
int j = foo(3);
int k = foo(100);
int m = j+k;
```

```asm
j main
foo:
  addi sp sp -8
  sw ra 4(sp)
  sw s0 0(sp)
  mv s0 a0
  bne s0 zero next:
    # addi a0 x0 0 , it's not needed since a0 is already assigned with 0 
    j end
  next:
    addi a0 s0 -1 
    jal ra foo 
    add a0 a0 s0
  end:
    lw ra 4(sp)
    lw s0 0(sp)
    addi sp sp 8
    jr ra
main :
  addi a0 x0 3
  jal ra foo
  addi s0 a0 0
  addi a0 x0 100
  jal ra foo
  addi s1 a0 0
  add a0 s0 s1 
  
```
 
