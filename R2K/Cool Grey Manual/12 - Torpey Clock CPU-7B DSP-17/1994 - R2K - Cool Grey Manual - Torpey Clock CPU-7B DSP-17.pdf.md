# 1994 - R2K - Cool Grey Manual - Torpey Clock CPU-7B DSP-17

Section of the R2K "Cool Grey" console manual (1994): pages 121–134 of the original 134-page package.

## Full text

### Page 1 (manual page 121) (OCR)

```text
WES
Ueetion 12
Torpey Clock
```


### Page 2 (manual page 122) (OCR)

```text
(no text found)
```


### Page 3 (manual page 123) (OCR)

```text
TORPEY TIME CPU-ZBIDSP-17 (WBS) REMOTE TIME DISPLAY TECHNICAL INSTRUCTION MANUAL First issue: Feb 15_ 999 Second Edition: Oct. 12, 999 Third Edition: Dec_ 999 Fourth Edition: Oct 2001 Fifth Edition: March 2003
Torpey Controls & Engineering Limited 98-2220 Midland Ave_ Scarborough, ON; Canada MIP 3E6 Tel. (416) 298-7788 Fax: (416) 298-7789 Toll-Free: 1-800-387-6141 E-mail: [e-mail removed] Internet: ww.torpeytime.com
```


### Page 4 (manual page 124) (OCR)

```text
(no text found)
```


### Page 5 (manual page 125) (OCR)

```text
TORPEY MODEL CPU-7B-WBS Page
CONTENTS
This Technical manual contains:
Installation and Technical Description
pages
Module Schematic
Drawing CPU-7B/2-1
Display Schematic
Drawing DSP-17/2-1
Warranty
'PRODUCT WARRANTY'
TORPEY CONTROLS: THE GOOD TIME PEOPLE'
```


### Page 6 (manual page 126) (OCR, spell-checked: 1 words corrected)

```text
TORPEY MODEL CPU-7B-WBS Page INTRODUCTION
The CPU-7BIDSP-17WBS DIGITAL TIME DISPLAY is a versatile display that is designed to be mounted in a control console: It is a 'slave' display of time data as delivered from a central Master Clock system.
On-board jumpers allow selection of different serial time data sources
It consists of a compact electronic board, which mounts an LED display board on one edge. The digits of the display are 0.56 in: high_
Power is derived from the console's 5 volt power supply. Both power and serial code input arrive on a 5- pin locking connector.
SPECIFICATIONS
Input Signal
SMPTEas used by Leitch EBU European Time Code ESE TC 76 code ESE TC 89 code ESE TC 90 code DQS from Torpey and Dynaquip: NPR used by National Public Radio (U.S.) WBS Timer code
Input Level
RS422 balanced, data line.
Display Type Display Size
LED (light emitting diode) seven segments_
0.56 in (14.2 mm.)
AM and PM Indicators
The AM indicator is at the top left corner of the display: The PM indicator is at the bottom right corner. These will light only when jumper J7 is in place See Section 4.)
Dimensions
Main board: 2.2 in deep X 3.3 in. wide_ Display board: 1.1 in x4.4 in.
Power requirement
5V DC at 300mA_
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```

<details><summary>As read by the OCR</summary>

```text
TORPEY MODEL CPU-7B-WBS Page WNTRODUCTION
The CPU-7BIDSP-17WBS DIGITAL TIME DISPLAY is a versatile display that is designed to be mounted in a control console: It is a 'slave' display of time data as delivered from a central Master Clock system.
On-board jumpers allow selection of different serial time data sources
It consists of a compact electronic board, which mounts an LED display board on one edge. The digits of the display are 0.56 in: high_
Power is derived from the console's 5 volt power supply. Both power and serial code input arrive on a 5- pin locking connector.
SPECIFICATIONS
Input Signal
SMPTEas used by Leitch EBU European Time Code ESE TC 76 code ESE TC 89 code ESE TC 90 code DQS from Torpey and Dynaquip: NPR used by National Public Radio (U.S.) WBS Timer code
Input Level
RS422 balanced, data line.
Display Type Display Size
LED (light emitting diode) seven segments_
0.56 in (14.2 mm.)
AM and PM Indicators
The AM indicator is at the top left corner of the display: The PM indicator is at the bottom right corner. These will light only when jumper J7 is in place See Section 4.)
Dimensions
Main board: 2.2 in deep X 3.3 in. wide_ Display board: 1.1 in x4.4 in.
Power requirement
5V DC at 300mA_
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```

</details>


### Page 7 (manual page 127) (OCR)

```text
TORPEY MODEL CPU-7B-WBS Page INSTALLATION
PHYSICAL INSTALLATION
Referring to the enclosed mechanical drawing, mounting holes are provided to allow easy installation in your console_ A red acrylic bezel is recommended for the viewing window:
CQDE SELECTION
Since the CPU-7B is designed to operate from many input codes, it is necessary to tell the processor which one to expect:
Jumpers J9, J1O, J11 and J12 are used: The following table defines these jumper positions.
CODE ESE TC76 ESE TC89 ESE TC9O DQS SMPTE
J9 OUT IN IN OUT OUT
J1O IN OUT 8 IN OUT
J11 IN OUt Ont OUT OUT
J12 OUT OUT IN OUT OUT
USE For ESE master clocks For ESE master clocks For ESE master clocks Torpey CLK-50 or Dynaquip master clocks For Leitch master clocks For the National Public Radio SOSS_ or Torpey GPS-1 Master Clock System As a remote display of Ward-Beck Timer
NPR
IN
OUT
WBS
OUT
IN
Your unit will normally come with the code selector jumpers set for the code as specified on the label attached to the packing material
CODE CONNECTION
To check that the module is working, apply power to it without connecting the input code: the unit will start with its display at 00:00:00 (or at 12:00.00 depending on jumper J7), and run by itself, with its decimal points flashing:
Connect the selected code, as described below_
DQS and SMPTE:
For use with SMPTE or DQS code; the display will automatically adjust to the incoming polarity of the signal. Therefore, the polarity of the DQS or SMPTE signals is not a concern:
ESE:
In the case of ESE codes, the code polarity must be respected because this code is normally distributed on unbalanced coaxial cable_ THE CENTER CONDUCTOR OF THE COAXIAL BNC CONNECTOR GOES TO PIN 5 OF THE CONNECTOR AND THE OUTSIDE COAXIAL SHIELD GOES TO PIN 4, If the ESE code is connected backwards, the display may show 'HELP 4' on its LEDs; or simply stop running_
NPR:
This code is connected via telephone-style modular plugs_ and will normally be supplied with the proper connection polarity for this system_ When using this code; see the addendum to this manual for set-up of your SOSS system to deliver time packets
Once the serial code is correctly connected, the clock will display the decoded time_ and the decimal points will stop flashing: If after running, the code is then interrupted for any reason, the decimal points will flash again, and the clock will continue to run on its own crystal.
WARNING: Flashing decimal points are an indication that the code has been disconnected
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```


### Page 8 (manual page 128) (OCR)

```text
TORPEY MODEL CPU-7B-WBS Page CIRCUIT DESCRIPTION
The CPU-7BIDSP-17 is made up of two circuit boards: a CPU-7B controller board and a DSP-17 display board. Each type of board is described separately in the following pages_
2.0 CPU-7B CONTROLLER
Please refer to drawing CPU-7B/2-1 Schematic for the following discussion:
2.1 CENTRAL PROCESSING UNIT
The Central Processing unit is the heart of the time display The MCU (Micro Controller Unit, U1) executes a program stored as a series of instructions in its internal ROM This program controls all aspects of the CPU-7B's function.
2.1.2 OSCILLATOR
C1, C2,and X1 are used in the oscillator circuit of the MCU (U1): The oscillator controls all the timing of the MCU:
2.1.3 POWER ON RESET AND WATCHDOG
When power is first applied to the CPU-7B, U3 resets the MCU (U1), by putting a momentary Hl on U1-9.
It also acts as a 'watchdog' circuit Pin U3-7 needs to be continuously triggered by the processor from U1-39 (DS1), or else its output U3-5 will go Hl and reset the processor at U1-9.
2.2 SERIAL DATA RECEIVER
The serial data receiver takes a balanced signal and converts it to a level suitable for the MCU (U1)_ The received input code is then available to the processor at U1-10 and at U1-12_
R10, R11, C7 , and U4 form a serial data receiver
2.3 DIGIT SELECTS
The MCU (U1) activates PO.0 (pin 39) through PO.5 (pin34) when a digit is to be activated. U2 inverts and buffers this signal to the display board connector_ R9 is a pull-up resistor network for these signals:
2.4 DISPLAY SEGMENT DRIVERS
Parallel segment data is presented by the MCU on port 2, pins 21 to 28. The parallel data is
delivered through R1 to R8, to Qi to Q8 respectively, which invert this signal and drive the segments of the LED's via the display board connector.
3.0 CODE SELECTION
Since the CPU-7B is designed to operate from many input codes; it is necessary to tell the processor which one to expect: See page 4.
Jumpers J9, J1O are wired to the MCU port PO.6 (pin 33) and PO.7 (pin 32) while J11 and J12 go to P3.6 (pin 16) and P3.7 (pin 17) . They are used to tell the processor which area of ROM memory to address, and thus which input code is expected.
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```


### Page 9 (manual page 129) (OCR, spell-checked: 1 words corrected)

```text
TORPEY MODEL CPU-7B-WBS Page
4.0 DISPLAY MODES
The mode of operation is what decides what time value will appear on the display: You have a choice of time zone offsets, including 30 minutes. 12-hour or 24-hour formats are also available_ The mode of operation is controlled by selectively installing jumpers (or closing a switch contact) on the jumper blocks J1 to J8. These jumpers are normally set at the factory (on certain products switches or external connections are provided so the customer may change the display) The Display Mode jumpers are numbered through 8_
When all jumpers are absent, the product will operate in the 24-hour mode, ie: no offset from incoming code.
Jumper #8 acts as a leading zero blanking enable When these pins are connected, hours values from 00 to 09 will appear as 0 to 9.
Jumper #7 converts the incoming code to 12-hour base, with AM and PM indicators lighting_ #6 adds 16 hours to the incoming code 1 2 30 minutes MODES by FUNCTION JUMPER 7654321 DISPLAY #1 COMMENTS oooo00 TIME 24 HR NO CONVERSION 1000000 TIME 12 HR Xoooo01 ADD 30 MINUTES X000010 ADD HOUR Xoo0100 ADD 2 HOURS X001OOO ADD 4 HOURS Xo1oooo ADD 8 HOURS X1ooooo ADD 16 HOURS
For example:
The desired time display is in the 24-hour mode with zero blanking, but with a time offset (addition) of 5 hours:
Install:
jumper #8 for leading zero blanking: jumper #4 for an offset of 4 hours_ jumper #2 for an offset of hour.
RESULT: 4 hours + hour = 5 hours_
If a negative time offset is required, imagine that you are advancing the time display to the next dav, so that; for example, if an offset of 3 hours is required, then advance the display by 21 hours (24-3). This case would call for J6 (16 hours) , J4 (4 hours), and J1 hour). Result: 16+4+1-21
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```

<details><summary>As read by the OCR</summary>

```text
TORPEY MODEL CPU-7B-WBS Page
4.0 DISPLAY MODES
The mode of operation is what decides what time value will appear on the display: You have a choice of time zone offsets, including 30 minutes. 12-hour or 24-hour formats are also available_ The mode of operation is controlled by selectively installing jumpers (or closing a switch contact) on the jumper blocks J1 to J8. These jumpers are normally set at the factory (on certain products switches or external connections are provided so the customer may change the display) The Display Mode jumpers are numbered through 8_
When all jumpers are absent, the product will operate in the 24-hour mode, ie: no offset from incoming code.
Jumper #8 acts as a leading zero blanking enable When these pins are connected, hours values from 00 to 09 will appear as 0 to 9.
Jumper #7 converts the incoming code to 12-hour base, with AM and PM indicators lighting_ #6 adds 16 hours to the incoming code 1 2 30 minutes MODES by FUNCTION JUMPER 7654321 DISPLAY #1 CQMMENTS oooo00 TIME 24 HR NO CONVERSION 1000000 TIME 12 HR Xoooo01 ADD 30 MINUTES X000010 ADD HOUR Xoo0100 ADD 2 HOURS X001OOO ADD 4 HOURS Xo1oooo ADD 8 HOURS X1ooooo ADD 16 HOURS
For example:
The desired time display is in the 24-hour mode with zero blanking, but with a time offset (addition) of 5 hours:
Install:
jumper #8 for leading zero blanking: jumper #4 for an offset of 4 hours_ jumper #2 for an offset of hour.
RESULT: 4 hours + hour = 5 hours_
If a negative time offset is required, imagine that you are advancing the time display to the next dav, so that; for example, if an offset of 3 hours is required, then advance the display by 21 hours (24-3). This case would call for J6 (16 hours) , J4 (4 hours), and J1 hour). Result: 16+4+1-21
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```

</details>


### Page 10 (manual page 130) (OCR, spell-checked: 1 words corrected)

```text
TORPEY MODEL CPU-7B-WBS Page DSP-17 DISPLAY BOARD
WTRODUCTION
The DSP-17 is a remote timer display board intended for use with the CPU-7 controller board. The display features 0.56 ins LEDs for hours, minutes and seconds display Please refer to the schematic labeled DSP-17 for connection of the displays to the CPU-7B board
TECHNICAL SUPPORT
If you require technical advice concerning the installation , setup, or repair of this unit; we may be reached during normal business hours (Eastern Time) at 1-800-387-6141
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```

<details><summary>As read by the OCR</summary>

```text
TORPEY MODEL CPU-7B-WBS Page DSP-17 DISPLAY BOARD
WTRODUCTION
The DSP-17 is a remote timer display board intended for use with the CPU-7 controller board. The display features 0.56 ins LEDs for hours, minutes and seconds display Please refer to the schematic labeled DSP-17 for connection of the displays to the CPU-7B board
TECHNICAL SUPPORI
If you require technical advice concerning the installation , setup, or repair of this unit; we may be reached during normal business hours (Eastern Time) at 1-800-387-6141
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```

</details>


### Page 11 (manual page 131) (OCR)

```text
TORPEY MODEL CPU-7B-WBS Page
ADDENDUM
SET-UP QF SOSS SYSTEMFOR NPR CODE
In order for any Torpey Clock to operate on the National Public Radio system, it must receive Time
Packets from the SOSS system, which is communicating with NPR headquarters, and receiving this data (among others)
It is necessary to ensure that the Time Packets are sent on the Control Bus, by running the SETUP program of your SOSS system
To do this:
Double-click on the SOSS icon of your 0S2 computer's screen: The picture of the satellite dish)
Double-click on SETUP as a choice on the screen
Log on using your security code (if applicable).
Click on 'Edit' in the Setup menu: (or use ALT-E):
5_
Select 'General Parameters' from this menu_
The resulting screen offers a list of options. The second line of this screen is:
Send Time Sync Packet Out Control Bus_
Click on this box to select this option.
Click on OK to save this, and return to the Setup Editor.
Double-click on the top left corner box of this screen to exit_
As a result of this action, your system is operating exactly as it was before, but with Time Packets sent approx every ten seconds, interspersed with the control data
You are now ready to install your Torpey NPR Clock: Choose a convenient location, plug in the power adapter, and connect the telephone-style modular plug to your NPR Control Bus_
When the unit is first powered up, it will begin counting from 00.00.00, with its colons flashing. After a few seconds, it will receive its Time Packet; and set itself to that time: The colons will stop flashing.
NOTE: If the time shown is not in your time zone, or if you desire conversion from 24-hour to 12-hour standard, then consult Section 4 of this manual for Time Offsets.
Theunitis delivered to operate_in the 24-hour mode_of_operation: That is, whatever is sent from the SOSS is displayed.
NOTE: IF THE COLONS OF THE DISPLAY BEGIN TO FLASH AFTER THE UNIT IS SYNCHRONIZED_ THIS IS AN INDICATION THAT THE UNIT HAS NOT RECEIVED A TIME PACKET FOR OVER A MINUTE_ AND IS RUNNING FROM ITS CRYSTAL FREQUENCY AS A REFERENCE CHECK THAT YOUR MODULAR PLUG IS STILL CONNECTED TO THE CONTROL BUS, AND THAT NOTHING HAS DISTURBED THE SOSS SETUP
TORPEY CONTROLS: THE 'GOOD TIME PEOPLE'
```


### Page 12 (manual page 132) (OCR, spell-checked: 2 words corrected)

```text
#-IF_
8 p | EJ 4 1 8 BA I3 1
1 P 2 #6
1 5 T
E 
1 8 7' 1 3 E 1 1 5 6 1 1 8 6 1 1 8 6 5 1
~3
2 1 6 1 1 1 1 3 7 H 8 { aa 1 g
2 4
3 Notes; s3zz3e
2n
1
2 N
9
2 N
Ctirt
= N
[ 0 0'
1 8
8 6 1
2 N
CNotu
G4ner DrO Gicc Si=
0 1 04n Fo 5 1 8 R 7 :N
Ono Fjezr L ] 5 8 8 8 27
01 ] 5
1
So 8 0
1 3 N
0O Eez
63 8
6 V 0 4 89 1 3 {
1 3 8
Nntho
F3SKX69
```

<details><summary>As read by the OCR</summary>

```text
#-IF_
8 p | EJ 4 1 8 BA I3 1
1 P 2 #6
1 5 T
E 
1 8 7' 1 3 E 1 1 5 6 1 1 8 6 1 1 8 6 5 1
~3
2 1 6 1 1 1 1 3 7 H 8 { aa 1 g
2 4
3 Notres; s3zz3e
2n
1
2 N
9
2 N
Ctirt
= N
[ 0 0'
1 8
8 6 1
2 N
CNotu
G4ner DrO Gicc Si=
0 1 04n Fo 5 1 8 R 7 :N
Ono Fjezr L ] 5 8 8 8 27
01 ] 5
1
S 0 8 0
1 3 N
0O Eez
63 8
6 V 0 4 89 1 3 {
1 3 8
Nntho
F3SKX69
```

</details>


### Page 13 (manual page 133) (OCR, spell-checked: 1 words corrected)

```text
~ 1 { 1 8 ELK 3 1 3 1 4 8: ! 0 2 2 5 1 83  N
~osanwS 3 3 zx
1 2ojsz L (0 3
{ 1 5 E 2 8 2
ANNNNNN coooul@ 3 8
7 cmooulo S
3
9
NNANNN cooowl{ 3 3 zx
IX
1 T@oau 3
8 3 3 4 3 3 3 4 2 ~ 2 4 R 2 4 8 3
```

<details><summary>As read by the OCR</summary>

```text
~ 1 { 1 8 E 1 K 3 1 3 1 4 8: ! 0 2 2 5 1 83  N
~osanwS 3 3 zx
1 2ojsz L (0 3
{ 1 5 E 2 8 2
ANNNNNN coooul@ 3 8
7 cmooulo S
3
9
NNANNN cooowl{ 3 3 zx
IX
1 T@oau 3
8 3 3 4 3 3 3 4 2 ~ 2 4 R 2 4 8 3
```

</details>


### Page 14 (manual page 134) (OCR, spell-checked: 2 words corrected)

```text
TORPEY CONTROLS ENGINEERING LIMITED
PRODUCT WARRANTY
Torpey Controls warrants all of its products:to-be free from defects in materials and workmanship under normal and proper use and service for one year from the date of shipment. Torpey Controls agrees to repair or replace without charge (except as noted in special provisions) all defective parts of said products which are returned, transportation prepaid, for inspection at its service centre within the period of the warranty, provided that such inspection discloses to the satisfaction of Torpey Controls what the defects are as specified above and provided also that the following conditions of this warranty have been met:"
The conditions of this warranty are that the equipment has not:
Been altered (other than by approved procedures of Torpey Controls), 2. Been subjected to misuse, improper maintenance, negligence Or accident; 3 Been damaged by excessive voltage or otherwise incorrect installation & connections, Had its serial number; OTr any part altered; defaced Or removed 5. Been used with components not supplied by Torpey Controls (except standard solid-state devices, fuses, batteries, LEDs o lamps)
Torpey Controls reserves the right; at our option, to supply replacement subassemblies O modules; which are expected to be installed by the owner's technical staff. Cost of this installation shall be borne by the purchaser or owner: Disposition of defective subassemblies Or modules shall be at our instructions
Fuses, batteries, lamps and LED indicators are excluded from the provisions of this warranty and as to these items no warranty, express Or implied; is made by Torpey Controls
The seller shall have the right of final determination as to the applicability of this warranty.
Equipment shall not be returned to the service centre for inspection, replacement O repair without authorization from Torpey Controls_
This warranty is in lieu of all other warranties expressed, implied or statutory, and all other obligations or liabilities on the part of 'Torpey Controls. No person; including any distributor; dealer, agent Or representative of Torpey Controls is authorized to assume for Torpey Controls any liability on its behalf or in its name, except to refer to this warranty herein contained_
In no event shall Torpey Controls be liable for claims, demands; O damages ofany nature, however denominated. The sole warranty liability shall be to repair defective items at the service centre o to supply replacement parts in accordance with the terms of this warranty.
*+****to**********
TORPEY CONTROLS: THE 'GOOD TIME' PEOPLE
```

<details><summary>As read by the OCR</summary>

```text
TORPEY CONTROLS ENGINEERING LIMITED
PRODLCT WARRANTY
Torpey Controls warrants all of its products:to-be free from defects in materials and workmanship under normal and proper use and service for one year from the date of shipment. Torpey Controls agrees to repair or replace without charge (except as noted in special provisions) all defective parts of said products which are returned, transportation prepaid, for inspection at its service centre within the period of the warranty, provided that such inspection discloses to the satisfaction of Torpey Controls what the defects are as specified above and provided also that the following conditions of this warranty have been met:"
The conditions of this warranty are that the equipment has not:
Been altered (other than by approved procedures of Torpey Controls), 2. Been subjected to misuse, improper maintenance, negligence Or accident; 3 Been damaged by excessive voltage or otherwise incorrect installation & connections, Had its serial number; OTr any part altered; defaced Or removed 5. Been used with components not supplied by Torpey Controls (except standard solid-state devices, fuses, batteries, LEDs o lamps)
Torpey Controls reserves the right; at our option, to supply replacement subassemblies O modules; which are expected to be installed by the owner's technical staff. Cost of this installation shall be borne by the purchaser or owner: Disposition of defective subassemblies Or modules shall be at our instructions
Fuses, batteries, lamps and LED indicators are excluded from the provisions of this warranty and as to these items no warranty, express Or implied; is made by Torpey Controls
The seller shall have the right of final determination as to the applicability of this warranty.
Equipment shall not be returned to the service centre for inspection, replacement O repair without authorization from Torpey Controls_
This warranty is in lieu of all other warranties expressed, implied or statutory, and all other obligations or liabilities on the part of 'Torpey Controls. No person; including any distributor; dealer, agent Or representative of Torpey Controls is authorized to assume for Torpey Controls any liability on its behalf or in its name, except to refer to this warranty herein contained_
In no event shall Torpey Controls be liable for claims, demands; O damages ofany nature, however denominated. The sole warranty liability shall be to repair defective items at the service centre o to supply replacement parts in accordance with the terms of this warranty.
*+****t0**********
TORPEY CONTROLS: THE 'GOOD TIME' PEOPLE
```

</details>

## Contents (JSON)

```json
{
 "file": "Consoles/1990-1999/R2K/1994 - R2K - Cool Grey Manualpdf (1).pdf",
 "sha256": "cb923a7211621275fa2d0d5b6baaa9bebc27f35221fbfe1462253487c3bcd007",
 "kind": "console",
 "models": [
  "R2K"
 ],
 "year": 1994,
 "pages": 134,
 "order": [
  {
   "page": 123,
   "dates": [
    {
     "year": 2001,
     "kind": "month",
     "text": "Oct 2001"
    },
    {
     "year": 2003,
     "kind": "month",
     "text": "March 2003"
    }
   ]
  }
 ]
}
```
