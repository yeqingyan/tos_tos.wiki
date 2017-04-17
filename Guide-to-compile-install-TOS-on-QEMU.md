Guide to compile/install TOS on QEMU

# 1. Install Virtualbox
We need Linux environment to compile TOS project and VirtualBox to build a virtual environment.  

Download VirtualBox from https://www.virtualbox.org/wiki/Downloads and install it.  
# 2. Setup virtual machine
We use Ubuntu 16.04 to build TOS kernel image.
## 2.1 Install Ubuntu on virtual machine
Download Ubuntu 16.04 LTS iso image from https://www.ubuntu.com/download/desktop.

Start VirtualBox, click the "new" button.  

Input name “TOS”, change type to Linux, click create, then click create again to finish.  

Select “TOS”, click “settings”->”Storage”->”Empty” under “Controller: IDE”  

Click the disk icon on the right, click “Choose Virtual Optical Disk File”, then choose the ubuntu image we downloaded and click OK.

Click start to start the virtual machine.

After system start, click “Install Ubuntu”->“Continue”->”Install Now”->”Continue”->”Continue”, input username and password, then click “Continue” again to start the installation.

## 2.2 Install Virtualbox guest additions in virtual machine
We need to install the VirtualBox guest additions in order to use share folder between host OS and virtual machine.

Start “TOS” virtual machine, from VirtualBoxVM menu, click “Devices”->”Insert Guest Additions CD Image…”->”Run”, wait until guest additions installed.

Shutdown the virtual machine completely (Do not just save the machine status, the virtual machine must be shut down in order to set up the share folder), in VirtualBox manager, select “TOS”, click “settings”->”shared folders”, select the folder you want to share with VirtualBox, select “Auto-mount” option, then click “OK” -> “OK”, after that start the TOS virtual machine again.

The share folder can be found at path /media/sf_[your_share_directory_name].
Change share folder permission by type the following command:

```
sudo adduser $USER vboxsf
```

# 3. Set up compiling environment
## 3.1 Install the toolchain
Open terminal, type the following command to install tools for compile TOS.

```
sudo apt-get install gcc-arm-none-eabi gdb-arm-none-eabi git 
```
## 3.2 Download TOS source code from GitHub
Open terminal, type the following command to download the TOS project.

```
git clone https://github.com/yeqingyan/tos_tos
```

## 3.3 Build TOS kernel for QEMU
Type the following command in terminal:

```
gedit tos_tos/Makefile
```

Change the second line, 

```
PLATFORM := raspi 
```

To:

```
PLATFORM := qemu
```

Save the file and type the following command to build TOS kernel for QEMU:

```
cd tos_tos && make 
```

# 4. Run TOS on QEMU
## 4.1 Build QEMU
Run the following command in terminal.

```
sudo apt-get install libglib2.0-dev libfdt-dev libpixman-1-dev zlib1g-dev libjson0 libjson0-dev
sudo apt-get install libsasl2-dev libsdl1.2-dev libseccomp-dev libsnappy-dev libssh2-1-dev
cd
git clone https://github.com/yeqingyan/qemu-tos.git
cd qemu-tos
./configure --enable-debug --target-list=arm-softmmu --disable-werror
make -j4
```

## 4.2 Run TOS on QEMU

```
cd ~/tos_tos
./run.sh
```

## 4.3 Debug TOS
The following command will run TOS with gdb attached.

```
cd ~/tos_tos
./run_nostart.sh
```

Open a new terminal then run

```
./rungdb.sh
```

Type command in gdb like:

```
b kernel_main
c
```

## 4.4 Connect TOS with train simulator
The following command will run TOS and connect it to train simulator.
Install package for train simulator

```
sudo apt-get install python-tk
```

Start train simulator first:

```
cd ~/tos_tos
./tools/train/train.pyw
```

Then start TOS in a new terminal with usb-serial support:

```
./run_train.sh
```

