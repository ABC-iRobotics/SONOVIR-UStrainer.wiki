Data transmission between US probe and PC uses a serial interface - with USB/Serial conversion.
 
#Serial port parameters
COM1...n, Baud rate=115200, Data bits=8, no Parity,  Stop bits=1
The COM port address is dinamically assigned for the US head, this has to be detected before use.

#Protocol
The datastream is transmitted as a string to the PC.

## Layout of the string
The data stream consists of continous blocks divided by a <space> character.

## Blocks

1st block: On or Off
  On: the orientation sensor is calibrated
  Off: the orientation sensor is not calibrated

2nd block: space _

3rd block: orientation sensor Yaw rotation angle in degrees, values between 0 and 179

4th block: space _

5th block: orientation sensor Pitch rotation angle in degrees, values between 0 and 179

6th block: space _

7th block: orientation sensor Roll rotation angle in degrees, values between 0 and 179


8th block: space _

9th block: the ID of the RFID under the position sensor in the format of 8 Hexadecimal numbers - that is 16 characters long

10th block: space _

## Example string 
on_158.02_15.32_53.12_e00401001a2eb17a_

After the line feed the sequence commences again. 
 
# Available commands

The transducer accepts 4 commands from the PC - where the 0001 is the address of the device 

 - Get ID 0001
 - Get Status 0001 
 - Get Data 0001
 - Do Stop 0001

## Get ID 0001
The transducer replies to the PC for the (Get ID 0001) command. It could be used to find the appropriate COM port to which the device is plugged in by polling all the available ports.

## Get Status 0001
The transducer sends it's current status to the PC as the reply to (Get Status 0001). There are three states the device can be in:
1. (Calibrating)
2. (STOP)
3. (DataSending)

## Get Data 0001
The transducer starts sending data in reply to the (Get Data 0001) command.

## Do Stop 0001
The transducer stops sending data and changes into the STOP state.
