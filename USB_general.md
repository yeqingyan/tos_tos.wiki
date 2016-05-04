# This page is deprecated
#USB
##Feature
* Not require Interrupt or DMA resources.
* Hot-pluggable

##Speed
* Low speed(Mouse)
* Full speed(Other devices)
* High speed(introduced in USB 2.0)

##Architecture
Tiered start topology  
![USB topology](http://www.usbmadesimple.co.uk/ums_g_pyra.gif)

* Single host controller and up to 127 'slave' devices
* host controller conntected to a hub

##Host is master
* All communications on USB must initiated by the host(except remote wakeup).
* 3 Type of host controller
	* OHCI(Open Host Controller Interface) 
	* UHCI(Universal Host Controller Interface)
	* EHCI(Extened Host Controller Interface)

##On-The-Go
* Allow a device to also become a limited role host.

##USB Cables
USB cable contain 4 wires. D+, D-, Vbus, GND.
We use Standard "A" plug.

##Power
* Self-powered, device which does not draw power from the bus.
* Bus-powered, device draws its power from the bus.

##USB is a Bus
At any point in time, only the host OR one device can be transmitting at a time.

#Reset
When host wants to start communicating with a device it will start by applying a 'Reset' condition.

#Keep Alive Signal
Sent at least once every millisecond on a low speed link, in order to keep the device suspending.

##Endpoints
Each endpoint is a source of sink of data. A device can have to 16 OUT and 16 IN endpoints.  
OUT means from host to device.  
IN means from device to host.  
Endpoint 0 is a special case which is a combination of endpoint 0 OUT and endpoint 0 IN, and is used for controlling the device.

##Package formats
First byte: Packet Identifier(PID) byte.  
4 packet formats:  

* Token Packet
* Data Packet
* Handshake Packet
* SOF Packet

##Transactions
A successful transaction is a sequence of three packets.  
OUT transactions: 
PID: DATA0 or DATA1

IN transaction:
PID: DATA0 or DATA1

Setup transation:
Always uses a DATA0 to start the data packet.

##Data Flow Types
###Bulk Transfers
###Control Transfers
Using Endpoint 0 OUT and Endpoint 0 IN
###Interrupt Transfer
###Isochronous Transfer
#Protocol
##Controlling a device
1. Device plugged
2. Host signal a USB reset. Device repsonse to address 0.
3. Host send request to find out maximum packet size. Get Descriptor (Device)
4. Host send Set Address request with a unique address to the device at address 0.
5. Host ask more details.
6. Host load device driver.
7. Driver seelct a configuration, sending a Set Configuration request to the device.

## Configuration
 Device contains a number of descriptors which help to define what the device is capable of. A device can have more than one configuration.  
 A device can have one or more interfaces. Each interface can have a number of endpoints. Each endpoint is a source or sink of data.