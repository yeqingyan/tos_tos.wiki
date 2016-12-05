Guide to compile/install TOS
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

## 3.3 Build TOS kernel for Raspberry Pi
Type the following command in terminal:

```
cd tos_tos && make 
```

# 4. Install TOS on Raspberry Pi
We use NOOBS to install Raspbian. Raspbian can also be installed directly to SD card by following the guide here, https://www.raspberrypi.org/documentation/installation/installing-images/README.md.

But from our experience, this guide above not working on some SD cards. Try install NOOBS if any problem occurs. 

## 4.1 Install Raspbian
Download NOOBS from https://www.raspberrypi.org/downloads/noobs/

Following the guide, https://www.raspberrypi.org/learning/software-guide/ to install NOOBS on SD card.

Power on Raspberry Pi to install Raspbian, after the install finished, restart Raspberry Pi to make sure the Raspbian installed successfully.

Plug out the SD card on Raspberry Pi, plug in the SD card in PC, there will be two partitions from the SD card, one is called boot, another is called recovery. The kernel.img can be found in boot partition, backup this file (just rename it).

## 4.2 Compile TOS for Raspberry Pi
In virtual machine, open terminal, type the following command:

```
gedit ~/tos_tos/Makefile
```

Make sure PLATFORM variable is "raspi" at the second line, then do 

```
cd tos_tos && make
```

After command finished, a file named kernel.img was created under the tos_tos folder, copy kernel.img to the shared folder, then copy it to SD card to replace the original kernel.img. 

Now plug the SD card back to Raspberry Pi, Power on the Raspberry Pi, the welcome message from TOS will shown.

