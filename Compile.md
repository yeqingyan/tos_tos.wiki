#GCC option
Option | Description
--- | ---  
 -g | Enable debug information 
 -Wall | Show warning message
 -nostdinc | Do not search standard system directories for header files
 -nostartfiles | Do not use standadrd system starup files when linking
 -fomit-frame-pointer | Do not keep frame pointer in a register
 -fno-defer-pop | Alway pop the arguments to each function call as soon as that function returns. 
 -mcpu=arm1176jzf-s | Raspberry Pi 1 Model B use CPU ARM1176JZF-S  

# Gcc option note
We need to use -nostartfiles option when linking, otherwise compiler will use standard system libraries to start.

Since ARM do not have assembly instruction for division, when we use division(/) and mod(%) in source code, arm-none-eabi-ld will raise a error like:

> "~/source/stdlib.c:54: undefined reference to `__aeabi_uidivmod'"
 
arm-none-eabi-gcc will provide us a library to implement the division and mod, so we use arm-none-eabi-gcc to create the elf file, and pass the link option to ld through -Wl option in gcc. For the same reason, we can't use -nostdlib options here, because we need stdlib to implment division and mod operation. 

#LD option
Option | Description
--- | ---  
 --section-start .init=0x10000 | init section start from 0x10000
 --section-start,.stack=0x8000 | stack section start from 0x8000 

#LD option note
Raspi will load image file to adderss 0x8000.
Qemu will load image file to address 0x10000, so let code start from address 0x10000 will keep elf files match while debug with qemu.
