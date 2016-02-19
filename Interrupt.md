QEMU use SP804 as Timer, PL190 as interrupt controller
#0 Setup stack pointer for SYS mode and IRQ mode in reset handler.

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