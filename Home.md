#Welcome to the TOS wiki!

The code is based on Raspberry Pi 1.

# 1. Setup environment
## 1.1 Ubuntu 
GNU toolchain

```bash
sudo apt-get install gcc-arm-none-eabi
```

Package for build QEMU

```bash
sudo apt-get install git libglib2.0-dev libfdt-dev libpixman-1-dev zlib1g-dev
sudo apt-get install libsasl2-dev libsdl1.2-dev libseccomp-dev libsnappy-dev libssh2-1-dev
```  

*Note* Check this [link](http://wiki.qemu.org/Hosts/Linux#Fedora_Linux_.2F_Debian_GNU_Linux_.2F_Ubuntu_Linux_.2F_Linux_Mint) if you meet problem when you compiling QEMU.

# 2. TOS on RaspbPi
## 2.1 Install Raspbian OS on RaspbPi  (Mac OS X)
Downlaod [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/).  
Identify the disk of your SD card

``` bash
diskutil list
```

Unmount SD Card:

``` bash
diskutil unmountDisk /dev/disk<disk# from diskutil>

```

Copy Image to SD card:

``` bash
sudo dd bs=1m if=image.img of=/dev/rdisk<disk# from diskutil>

```

Eject SD card:

``` bash
diskutil eject /dev/disk<disk# from diskutil>
```

## 2.2 Build TOS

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

Copy TOS to sdcard, remember backup the kernel.img on sdcard, replace it with our kernel.img.

#3. TOS on QEMU
##3.1 Build QEMU with Raspi and GPIO support 
If qemu do not install under home folder, you need to change QEMU path in tos_tos/run.sh.

```bash
cd ~
git clone https://github.com/yeqingyan/qemu-tos.git
cd qemu-tos
./configure --enable-debug --target-list=arm-softmmu
make -j4
```

Build TOS

```bash
cd ~
git clone https://github.com/yeqingyan/tos_tos
cd tos_tos
make 
```

##3.2 Run QEMU
```bash
./run.sh
```

##3.3 Run QEMU with support support

```bash
./run_nostart.sh
```

Open a new tab, run

```bash
./rungdb.sh
```


