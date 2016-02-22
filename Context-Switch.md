#Part 1. Without interrupt
TODO Our SP is not align to 8 here.

When a new process is created, the stack is like this:

| HighAddress |
| --- |
| Param |
| Self |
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
| LowAddress |

Param is the paramters while initiliaze the new process.
Self is the address of pcb structure which contain the process itself.
Address of new process contain the the start function of the new process.

#Note
In resign() function, we must use all inline-assembly code to do the context-switch, otherwise, if the gcc compiler find there were c code in that function, it will add assembly code before and after our own code, which will push more data into stack. 

# 
Operating modes: User, FIQ, IRQ, Supervisor, About, System, Undefined.

ARM have 16 general registers r0-r15 and one CPSR register(Current Program Status Register), one SPSR(Saved Program Status Register).

Registers r0-r13: hold data or address values.

Register r14: Link Register(lr), receives the return address when a bl instruction is executed. 

Register r15: Program Coutter(pc), 

Saved Program Status Register: Accessible in Privileged modes(System Mode)

