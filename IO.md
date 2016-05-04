# This page is deprecated
#Part 1. IO without interruption
We use polling IO before implement interruption, we can use serial or parallel communication to send/receive data between two Raspberry Pi. To avoid make the wiring too complicated, we implement serial communication.

The unit of our data is 1 byte, so we send/receive 8 bits in write/read function. Following are the pseudo code for read/write on Terminal/TOS.

##Terminal Side
Write

	For i from 0 to 7:
	    IF TERMINAL_WRITE_STATUS != IDLE:
	        ERROR
	    // Make sure tos side is ready
	    While TOS_READ_STATUS != IDLE:
	        Wait()
	
	    Write to TERMINAL_OUTPUT_BITS
	    TERMINAL_WRITE_STATUS = MSG_SENT
	    While TOS_READ_STATUS == IDLE:
	        Wait()
	    TERMINAL_WRITE_STATUS = IDLE


Read

	For i from 0 to 7:
	    IF TERMINAL_READ_STATUS != IDLE:
	        ERROR
	    While TOS_WRITE_STATUS == IDLE:
	        Wait()
	    Read from TOS_INPUT_BITS
	    TERMINAL_READ_STATUS = BUSY
	
	    // Make sure tos side is finished
	    While TOS_WRITE_STAUTS == BUSY:
	        Wait()
	    TERMINAL_READ_STATUS = IDLE
        
~~~c   
Raspbian Side
-------------
For BIT0 to BIT7:
    // Wait TOS side to write
    While TOS_WRITE_PIN == 0:
        Wait()
        
    Read from TOS_OUTPUT_BIT_PIN
    Set RASPBIAN_READ_PIN = 1

    While TOS_WRITE_PIN == 1:
        Wait()        
    RASPBIAN_READ_PIN = 0        
~~~

##TOS Side
Read

	For i from 0 to 7:
	    IF TOS_READ_STATUS != IDLE:
	        ERROR
	    While TERMINAL_WRITE_STATUS == IDLE:
	        Wait()
	    Read from TERMINAL_INPUT_BITS
	    TOS_READ_STATUS = MSG_RECEIVED
	    
	    // Make sure terminal side is finished
	    While TERMINAL_WRITE_STATUS != IDLE:
	        Wait()
	    TOS_READ_STATUS = IDLE

Write

	For i from 0 to 7:
	    IF TOS_WRITE_STATUS != IDLE:
	        ERROR
	    // Make sure terminal side is ready
	    While TERMINAL_READ_STATUS != IDLE:
	        Wait()
	
	    Write to TOS_OUTPUT_BITS
	    TOS_WRITE_STATUS = MSG_SENT
	    While TERMINAL_READ_STATUS != MSG_RECEIVED:
	        Wait()
	    TOS_WRITE_STATUS = IDLE

~~~      
TOS Side
-------- 
For Bit0 to Bit7:
    // Make sure Raspbian side is read
    While RASPBIAN_READ_PIN != 0:
        Wait()

    Write bit to TOS_OUTPUT_BIT_PIN
    Set TOS_WRITE_PIN = 1
    While RASPBIAN_READ_PIN != 1:
        Wait()
    TOS_WRITE_PIN = 0
~~~            
