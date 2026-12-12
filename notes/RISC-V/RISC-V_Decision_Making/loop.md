> [!TIP] Learn one loop, learn them all
> Once we learn how to write conditional branches with one loop, we can apply the same branching method to all loops. (e.g. `while, for, do-while`)

code C have loop
```c
int arr[20];
... // fill arr with data
int sum = 0;
for (int i=0; i<20; i++) {
    sum += arr[i];
}
// ...
```

RISC-V Translation 
```asm
  # initialy x8 stor the address of arr
  add x9, x8, x0 # x9 = &arr[0]
  add x10, x0, x0# x10 = sum = 0
  add x11, x0, x0# x11 = i = 0
  addi x12, x0, 20
Loop:
  bge x11, x12, End
  lw x13, 0(x9) # x13 = arr[i]
  add x12, x12, x13 # x12 += x13
  addi x9, x9, 4 # x9 = &arr[i+1]
  addi x11, x11, 1 # i++
  j Loop
End:
```
> [!NOTE] answer
> 1. x8, E. &arr[0]
> 2. x11, B. i
> 3. x9, G. &arr[i]
> 4. x12, F. arr[i]
> 5. x10, A. sum 
> 6. x13, C. 20


> [!NOTE] when loop in RISC-V is similar to C
> Implementing loops in assembly is similar to writing loops with goto syntax. 
> to convert loop easy from C to RISC-V use convert loop  using `if` and `goto`  

==**Ex**==
code C 
```c
startline;
while(cond) {
    line1;
    line2;
    incline;
} 
line3;
```

code C converted to `goto`
```c
startline;
Loop:
if(!cond) goto AFter_Loop 
    line1;
    line2;
    incline;
    goto Loop
AFter_Loop:
line3
```

==Ex2==
code C
```c
do {
    line1;
    line2;
} while(cond)
line3;
```
code C with loop converted to `goto`
```c
Loop:
  line1;
  line2;
if (!cond) goto Loop
  line3
```

