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




