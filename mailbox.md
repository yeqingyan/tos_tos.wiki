# This page is deprecated
Mailbox let ARM access these channels on Raspberry pi:

#TODO Setup Power in QEMU


* 0: Power managerment
* 1: Framebuffer
* 2: Virtual UART
* 3: VCHIQ
* 4: LEDs
* 5: Buttons
* 6: Touch screen
* 7: 
* 8: Property tags (ARM -> VC)
* 9: Property tags (VC -> ARM)

# Mailbox registers
Base address: 0x2000B880
##  Offset
Mailbox | Peek  | Read/Write | Status | Sender | Config
---|---|---|---|---|---
0|0x10|0x00|0x18|0x14|0x1c
1|0x30|0x20|0x38|0x34|0x3c

#General procedure

To read from a mailbox:
1. Read the status register until the empty flag is not set
2. Read data from the read register
3. If the lower four bits do not match the channel number desired then repeat from 1
4. The upper 28 bits are the returned data

To write to a mailbox
1. Read the status register until the full flag is not set
2. Write the data (shifted into the upper 28 bits) combined with the channel (in the lower four bits) to the write register