# This page is deprecated
# Overview

*Software*
* USB device drivers
* USB Core
* USB host controller driver (HCD)

*Hardware*
* USB host controller
* USB device

# Descriptor

* Device 
* Configuration (Active | Standby | Initialization)
* Interfaces (Speaker, Volume control buttons)
* Endpoints ( IN | OUT )

# Control endpoints
Configure the device, get information about it.

control endpoint(endpoint0)

# Interrupt endpoints
For keyboards
Transfer small amount of data at a fixed rate, each time the hosts asks the devices for data.

# Rapberry Pi
## Global Registers structure

Type | Variable
--- | ---
int | Config
int | FrameInterval
int | FrameNumber
int | Reserved
int | FifoStatus
int | Interrupt
int | InterruptMask
int | FrameList
int[?] | Reserved?
int | Port
int[?] | Reserved?
int[?] | Channel

