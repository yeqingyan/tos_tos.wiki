
# Interrupt & Timer 

## Raspberry Pi 
In Raspberry Pi, Timer and Interrupt controller are on BCM2835(SoC). 

## QEMU
In QEMU, Timer use SP804(ARM Dual Timer Model), Interrupt controller use PL190.

So the code for interrupt and timer interrupt need to be coded individually.

# Get base address for PL190 and SP804
Run follow command to start qemu:

```
qemu-system-arm -M versatilepb -cpu arm1176 -nographic -serial /dev/null
```

After seen qemu() prompt, type "info qtree" to get device list. We got:

```
dev: sp804, id ""
    freq0 = 1000000 (0xf4240)
    freq1 = 1000000 (0xf4240)
    irq 1
    mmio 00000000101e3000/0000000000001000
dev: sp804, id ""
    freq0 = 1000000 (0xf4240)
    freq1 = 1000000 (0xf4240)
    irq 1
    mmio 00000000101e2000/0000000000001000
dev: pl190, id ""
    gpio-in 32
    irq 2
    mmio 0000000010140000/0000000000001000
```

There are two SP804 here, we only use the one of them. The base address is 0x101e2000(As shown above).
The PL190 interrupt controller base address is 0x10140000. 