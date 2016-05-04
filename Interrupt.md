# This page is deprecated
#Initialization
Setup stack pointer for SYS mode and IRQ mode in reset handler.

#1. Enable Timer Interrupt Request
 
#2. Choose timer
There is 5 timer in BCM2835: 4 System Timer, 1 ARM Timer.

4 System Timer increased by rate of 1MHz. Timer 0 and Timer2 are used by GPU. Timer 1 and Timer 3 can by used by OS.
1 ARM timer is derived from the system clock, which means its frequency is also 1MHz. According to BCM2835 document 14.1:

> This clock can change dynamically e.g. if the system goes into reduced power or in low power mode. Thus the clock speed adapts to the overal system performance capabilities. For accurate timing it is recommended to use the system timers. 

For context switch, we do not require accurate timing, so we are going to use ARM Timer.

#3. Setup up timer frequency
We want to the timer IRQ send by 1kHz. So not pre-scale will be used in ARM Timer, then the count need to be 1MHz/1kHz = 1000, here we send it to 0x400(1024).

#4. Enable Interrupt 
CPSR Register store the bit to disable IRQ(bit 7).
cpsr_c in assembly code only contain the control_bit in CPSR register, avoid update other parts of state register.

TODO:
C define irq function

TODO
vector ldr [pc, [pc, #24]] is wrong.

TODO 
why use .word here.

# Interrupt in ARM

Interrupt | Priority
---|---
Reset interrupt | Highest
Data Abort | 
FIQ (Fast interrupt) | 
IRQ (Normal interrupt) | 
Prefetch Abort | 
undefined instructions, Software interrupts(SWI) | Lowest
 
SWI: Trigger by "SWI" instruction.

IRQ is masked, when FIQ is entered.

# x86 Interrupt controller 
x86 architecture using I/O port talk to hardware like 8259A(Interrupt Controller).
Intel x86s PC may have 1 or 2 8259A.
* Port 0x20-0x21 for first interrupt controller(8259A-1)
* Port 0xA0-0xA1 for second interrupt controller(8259A-2)
See function re_program_interrupt_controller() in intr.c    

# ARM interrupt controller
ARM architecture do not have port, all communication with hardware is done via memory-mapped I/O.
The base address to access interrupt controller on ARM is 0x7E00B000, this address is given by Raspberry Pi 
hareware document(BCM2835 Manual Section 7.5).

To communicate with ARM interrupt controller, read/write to BaseAddress(0x7E00B000)+Offset.

Address offset | Name
--- | ---
0x200 | IRQ basic pending
0x204 | IRQ pending 1
0x208 | IRQ pending 2
0x20C | FIQ control
0x210 | Enable IRQs 1
0x214 | Enable IRQs 2
0x218 | Enable Basic IRQs
0x21C | Disable IRQs 1
0x220 | Disable IRQs 2
0x224 | Disable Basic IRQs

# Load interrupt descriptor table
## X86
Using "lidt" (Load Interrupt Descriptor Table) instruction to load the interrupt table address to interrupt descriptor table register(IDTR).

## ARM
ARM do not have a register to store interrupt table, the interrupt table is loaded at a known address start from 0x0000000.
Interrupt are categoried into 8 groups. When an interrupt happened, function at corresponding address will be called. 
We need to implement the handler by ourselves.

Address | Interrrupt handler
---|---
0x00000000 | Reset handler
0x00000004 | Undefined instruction handler 
0x00000008 | SWI interrupt handler
0x0000000C | Abort (prefetch) handler
0x00000010 | Abort (data) handler
0x00000018 | IRQ Interrupt handler
0x0000001C | FIQ Interrupt handler

For example, the timer interrupt will go to IRQ interrupt.
 
x86 interrupt table have 256 entries, in ARM there are only 8 entries, so in each interrupt handler we need to identify the generated interrupt by reading the IRQ pending registers in Raspi(0x7E00B200-0x7E00B208).

# States Register
x86 store the interrupt mask status in EFLAG register, ARM store the interrupt mask in CPSR register.

# Context Switch

|x86 |
| --- |
|Param | 
| Self |
| 0 |
| EFLAGS | 
| CS | 
| ptr\_new\_proc | 
| EAX - EDI | 

| ARM |
| --- |
| Param |
| Self |
| 0 |
| ptr\_new\_proc |
| r12 - r0 |
| CPSR_FLAGS |
