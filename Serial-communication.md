Communication between device and computer is over UART protocol (using a *ch341* IC UART 
to USB adapter). Baudrate is set at 115200 bauds and all the data is sent by plain text
with the *gb2312* chinese charset encoding. Other charset won't work. (for example: if 
you use the arduino serial monitor you won't send commands to device).

```
 ________                   __________
|        |    UART-USB     |          |
| Device |<--------------->| Computer |
|________|  115200 bauds   |__________|
```

## Commands
List of commands that computer can send to device:

| Instruction | Description                       |
|:-----------:|-----------------------------------|
|      Q      | Connect to device                 |
|      W      | Disconnect from device            |
|  V[0-9]{4}  | Set output voltage to ##.## V     |
|  I[0-9]{4}  | Set output current to #.### A     |
|      X      | Enable time protection            |
|      Y      | Disable time protection           |
|  H[0-9]{2}  | Set ## hours of time protection   |
|  M[0-9]{2}  | Set ## minutes of time protection |
|  S[0-9]{2}  | Set ## seconds of time protection |
|  B[0-9]{4}  | Set voltage protection at ##.## V |
|  D[0-9]{4}  | Set current protection at #.### A |
|  E[0-9]{4}  | Set power protection at ###.# W   |
|      O      | Load M1 preset config values      |
|      P      | Load M2 preset config values      |
|      Z      | Reset status flag                 |
|      N      | Turn output supply ON             |
|      F      | Turn output supply OFF            |
|      U      | Update firmware (not implemented) |

Some aclarations:
* Protections are maximum values admited at output, when exceeded device turns off output.
  When some protection is activated the status flag change. More info at status flags.
* M1 & M2 presets are useful for DC580, I suppose this is for loading presaved values.
* Reset status flag is for clear status when a protection is activated.
  
All of these instructions are followed by `\r\n`. Here are some examples:
```java
serial.writeString("Q\r\n")     // connect to device
serial.writeString("V0330\r\n") // Set output voltage to 3.3v
serial.writeString("H11\r\n")   // Set time protection to 11:##:##
serial.writeString("M26\r\n")   // Set time protection to ##:26:##
serial.writeString("N\r\n")     // Turn output on
```

## Status snapshots
Device sends information of status to de computer in a some sort of "snapshot" that 
contains all values concatenated and each one sepparated by an 'A' character. There are 
four  different types of status snap distinguished by number of fields: 7, 9, 15 or 17
(I saw another version with different number of fields :sweat:).

## Device identification
When computer sends to device the connection command, the device identifies itself by
sending a pair of characters (followed by '\r\n' too):

| Code | Device   |
|:----:|----------|
|  KB  | DC-6006L |
|  MB  | DC-580   |

## Status flags

| Flag code | Description                |
|:---------:|----------------------------|
|    OK     | Normal status              |
|    OVP    | Overvoltage protection     |
|    OCP    | Overcurrent protection     |
|    OPP    | Overpower protection       |
|    OTP    | Overtemperature protection |
|    OHP    | Overtime protection        |

## General sequence diagram of communication

[[images/main_sequence.png|General sequence diagram]]
