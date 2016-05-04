# This page is deprecated
# QEMU Virtualiztion
## Build QEMU with Raspi and GPIO support 
Currently, QEMU do not support raspi, in QEMU development branch, it only support Raspi 2 now. The Qemu raspi virtualization is based on qemu-riscos by Sergio L. Pascual.

Build: 

    git clone https://github.com/yeqingyan/qemu-tos.git
    cd qemu-tos
    ./configure --enable-debug --target-list=arm-softmmu
    make -j4

## Preparation
Since Qemu will load our kernel.img to the memory starting at address 0x10000, but the Raspberry need our code start at 0x8000. To make an image for qemu, change PLATFORM variable in tos/Makefile to qemu:

    PLATFORM := qemu
    
## main steps
**Run QEMU**

Run qemu with debug enabled. -s will open a gdbserver on TCP port 1234, -S do not start the CPU at startup.

    ~/qemu_rpi/qemu-tos/arm-softmmu/qemu-system-arm -s -S -M raspi -cpu arm1176 -kernel kernel.img -nographic -serial /dev/null 2>qemu.log

QEMU Options | Description
--- | ---
-s | Shorthand for -gdb tcp::1234, open a gdbserver on TCP port 1234
-S | Do not start CPU at startup(Wait for attach gdb)
-M raspi | Select Raspi as Emulated Machine
-cpu arm1176 | Select CPU
-kernel kernel.img | Select kernel


**Run gdb**

Open another terminal window, run gdb. Using option -tui to open a text user interface. gdb_cmd file will be executed to setup up the debug environment.

    arm-none-eabi-gdb -tui -x gdb_cmd
    
GDB Options | Description
--- | ---
-tui | Start gdb text ui
-x gdb_cmd| Execute gdb command from file gdb_cmd

**Start debug**

Setup break pointer before run gdb, you should be able to debug by use gdb now.

    (gdb) b main
    (gdb) c 
    
# GPIO Virtualization
We using socket to virtualize GPIO.


~~GPIO virtualization by using shared memory. Use 6666 as key to create share memory.
Python need to install sysv-ipc~~

    pip install sysv-ipc
    
~~Data store in share memory are usnig little-endian. For example, offset 0x34 store GPIO Pin level, they are mapped as following table.~~

| Memory Address | 0x34 | 0x35 | 0x36 | 0x37 |
| --- | --- | --- | --- | --- |
| Pin | Pin7 - 0 | Pin15 - 8 | Pin23 - 16 | Pin31 - 24 |     
# Run Terminal 
Download TOS-terminal, it need tkinter to draw the GUI.
For Ubuntu, install python and tkinter:
    
    sudo apt-get install python python-tk idle python-pmw python-imaging 

Downoad TOS-terminal code:

    git clone https://github.com/yeqingyan/tos_terminal.git
    cd tos_terminal
    
In Terminal/gpio/gpiopins.py.
For Raspi use:
    
    import RPi.GPIO as GPIO
    
For qemu simulation use:
    
    import RPI_qemu as GPIO

Run terminal, click get button to print message.            
    
    python terminal.py