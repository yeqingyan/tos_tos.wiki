# This page is deprecated
# 1. Requirement

## 1.1 Install GNU toolchain 
### 1.1.1 Ubuntu

```bash
sudo apt-get install gcc-arm-none-eabi
```

## 1.2 TOS on RaspbPi
### 1.2.1 Install Raspbian OS to sdcard (MAC OSX)
#### 1.2.1.1 Downlaod [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)
#### 1.2.1.2 Identify the disk of your SD card

``` bash
diskutil list
```
#### 1.2.1.3 Unmount SD Card

``` bash
diskutil unmountDisk /dev/disk<disk# from diskutil>

```
#### 1.2.1.4 Copy Image to SD card

``` bash
sudo dd bs=1m if=image.img of=/dev/rdisk<disk# from diskutil>

```
#### 1.2.1.5 Eject SD card

``` bash
diskutil eject /dev/disk<disk# from diskutil>
```

### 1.2.2 Build TOS
```bash
cd ~
git clone https://github.com/yeqingyan/tos_tos
cd tos_tos
```

Change Makefile 2nd line:

```
PLATFORM := qemu

```

to

```
PLATFORM := raspi
``` 
Then 

```bash
make 
```

kernel.img will under tos_tos folder.

### 1.2.3 Copy TOS to SDCARD
Backup the kernel.img on sdcard, replace it with our kernel.img

## 1.3 TOS on QEMU
### 1.3.1 Build QEMU with Raspi and GPIO support 
If qemu do not install under home folder, you need to change QEMU path in tos_tos/run.sh.

```bash
cd ~
git clone https://github.com/yeqingyan/qemu-tos.git
cd qemu-tos
./configure --enable-debug --target-list=arm-softmmu
make -j4
```
### 1.3.2 Build TOS
```bash
cd ~
git clone https://github.com/yeqingyan/tos_tos
cd tos_tos
make 
```
### 1.3.3 Run on QEMU
```bash
./run.sh
```
### 1.3.4 Run on QEMU with GDB server
Run TOS on QEMU, but wait for gdb

```bash
./run_nostart.sh
```

Open a new tab, run

```bash
./rungdb.sh
```

# 2. GCC option
Option | Description
--- | ---  
 -g | Enable debug information 
 -Wall | Show warning message
 -nostdinc | Do not search standard system directories for header files
 -nostartfiles | Do not use standadrd system starup files when linking
 -fomit-frame-pointer | Do not keep frame pointer in a register
 -fno-defer-pop | Alway pop the arguments to each function call as soon as that function returns. 
 -mcpu=arm1176jzf-s | Raspberry Pi 1 Model B use CPU ARM1176JZF-S  

## 2.1 Gcc option note
We need to use -nostartfiles option when linking, otherwise compiler will use standard system libraries to start.

Since ARM do not have assembly instruction for division, when we use division(/) and mod(%) in source code, arm-none-eabi-ld will raise a error like:

> "~/source/stdlib.c:54: undefined reference to `__aeabi_uidivmod'"
 
arm-none-eabi-gcc will provide us a library to implement the division and mod, so we use arm-none-eabi-gcc to create the elf file, and pass the link option to ld through -Wl option in gcc. For the same reason, we can't use -nostdlib options here, because we need stdlib to implment division and mod operation. 

# 3. LD option
Option | Description
--- | ---  
 --section-start .init=0x10000 | init section start from 0x10000
 --section-start,.stack=0x8000 | stack section start from 0x8000 

## 3.1 LD option note
Raspi will load image file to adderss 0x8000.
Qemu will load image file to address 0x10000, so let code start from address 0x10000 will keep elf files match while debug with qemu.

# TODO 
* Tools for build QEMU
