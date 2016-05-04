# This page is deprecated
#Part 1. Without interrupt
Note: Our SP is not align to 8 bytes here.

When a new process is created, the stack is like this:

| HighAddress |
| --- |
| Param |
| Self |
| 0 |
| Address of new process |
| r12 |
| r11 |
| r10 |
| r9 |
| r8 | 
| r7 |
| r6 |
| r5 |
| r4 |
| r3 |
| r2 |
| r1 |
| r0 |
| CPSR_FLAG |
| LowAddress |

Param is the paramters while initiliaze the new process.
Self is the address of pcb structure which contain the process itself.
Address of new process contain the the start function of the new process.
CPSR_FLAG will load to CPSR before start the new process to enable interrupt.

#Note
In resign() function, we must use all inline-assembly code to do the context-switch, otherwise, if the gcc compiler find there were c code in that function, it will add assembly code before and after our own code, which will push more data into stack. 