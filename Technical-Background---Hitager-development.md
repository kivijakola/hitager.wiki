Hitager offers a set of commands for communication with RFID transponders and with the base station IC PCF7991.
In the next chapters, some of the most basic commands are described:

# Communication with base station IC (PCF7991)
Before starting the RFID communication, the PCF7991 needs to be configured properly. This is completely handled in the hitaguino code.
For writing any values to the PCF7991, first set the single bit values of its corresponding page, then send the whole page. 
In the example below, first the "transmitter disable" (txdis) bit in config page 1 is set to zero, then the page is sent to the PCF7991.

`AbicConf_Page1.txdis = 0; ` <br>
`writePCF7991Reg(AbicConf_Page1.byteval,8);//rf on`

However, some of the settings can even be changed during runtime using the Hitager GUI.

# Communication with RFID tag
In order to send data to the tag, these must be coded in a special format to the hitaguino over the UART interface.
Let's consider we want to send a Hitag2 "read ID" command `0b11000 `to the tag.
For this we send `i05C0 `to the hitaguino, which can be translated as follows:<br>
i : Send RFID data<br>
05: Data length in hex -> 5bit<br>
C0: Payload 0b1100 0000 (only the amount of bits specified before are sent)<br>

After sending the data, hitaguino autmatically switches into receiver mode and the response is read from the tag.
