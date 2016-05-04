#Welcome to the TOS wiki!

The code is based on Raspberry Pi 1.

# TOS Setup instruction
## TODO 
* Tools for build QEMU


## Setup environment
### GNU toolchain 
####Ubuntu

```bash
sudo apt-get install gcc-arm-none-eabi
```


##TOS on RaspbPi
###Install Raspbian OS to sdcard (MAC OSX)
####1. Downlaod [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)
####2. Identify the disk of your SD card

``` bash
diskutil list
```
####3. Unmount SD Card

``` bash
diskutil unmountDisk /dev/disk<disk# from diskutil>

```
####4. Copy Image to SD card

``` bash
sudo dd bs=1m if=image.img of=/dev/rdisk<disk# from diskutil>

```
####5. Eject SD card

``` bash
diskutil eject /dev/disk<disk# from diskutil>
```

###Build TOS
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

###Copy TOS to SDCARD
Backup the kernel.img on sdcard, replace it with our kernel.img

## TOS on QEMU
### Build QEMU with Raspi and GPIO support 
If qemu do not install under home folder, you need to change QEMU path in tos_tos/run.sh.

```bash
cd ~
git clone https://github.com/yeqingyan/qemu-tos.git
cd qemu-tos
./configure --enable-debug --target-list=arm-softmmu
make -j4
```
###Build TOS
```bash
cd ~
git clone https://github.com/yeqingyan/tos_tos
cd tos_tos
make 
```
###Run on QEMU
```bash
./run.sh
```
###Run on QEMU with GDB server
Run TOS on QEMU, but wait for gdb

```bash
./run_nostart.sh
```

Open a new tab, run

```bash
./rungdb.sh
```


