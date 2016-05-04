# This page is deprecated
#Register 
ARM have 16 general registers r0-r15 and one CPSR register(Current Program Status Register), one SPSR(Saved Program Status Register).

Registers r0-r13: hold data or address values.

Register r14: Link Register(lr), receives the return address when a bl instruction is executed. 

Register r15: Program Coutter(pc), 

SPSR(Saved Program Status Register): Accessible in Privileged modes(System Mode)

Register | Name | Usage
--- | --- | ---
R13(sp) | Stack Pointer | Hold the Stack Pointer 
R14(lr) | Link Register | Hold subroutine return addresses. 
R15(pc) | Program Counter | Hold next instruction
CPSR | TODO | TODO
SPSR | Saved Program Status Register | In exception mode, SPSR store the value of CPSR when exception occurs

# TODO Banked Register

# Operating modes
Operating modes: User, FIQ, IRQ, Supervisor, About, System, Undefined.

We only use IRQ and System here.





