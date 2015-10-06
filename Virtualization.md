# QEMU
    qemu-system-arm -M versatilepb -cpu arm1176 -kernel kernel.img -nographic -serial /dev/null
Reference:
<http://www.bravegnu.org/gnu-eprog/arm-lab.html>

# Using QEMU Debug
## Preparation
Since Qemu will load our kernel.img to the memory starting at address 0x100000, but the arm-none-eabi-ld will link our code to 0x8000 by default. To make these address match, make sure add the following option into link command.

    --section-start .init=0x10000

## main steps
**Run QEMU**

Run qemu with debug enabled. -s will open a gdbserver on TCP port 1234, -S do not start the CPU at startup.

    qemu-system-arm -s -S -M versatilepb -cpu arm1176 -kernel kernel.img -nographic -serial /dev/null

**Run gdb**

Open another terminal window, run arm-none-eabi-gdb(Attention! Do not run gdb here). Option -tui open a text user interface.

    arm-none-eabi-gdb -tui

**Config gdb**

In gdb, connect to qemu gdb server.

    (gdb) target remote localhost:1234
   Load symbol file.
   
    (gdb) symbol-file build/output.elf
   Setup layout.
   
    (gdb) layout src
    (gdb) layout regs
    
   You should be able to see the source code and register information on the gdb screen.

**Start debug**

Setup break pointer before run gdb, you should be able to debug by use gdb now.

    (gdb) b main
    (gdb) c 
    