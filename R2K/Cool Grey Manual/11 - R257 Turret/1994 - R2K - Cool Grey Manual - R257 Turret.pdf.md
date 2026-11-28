# 1994 - R2K - Cool Grey Manual - R257 Turret

Section of the R2K "Cool Grey" console manual (1994): pages 107–120 of the original 134-page package.

## Full text

### Page 1 (manual page 107) (OCR)

```text
WBS
8ection 11
Turret
```


### Page 2 (manual page 108) (OCR)

```text
(no text found)
```


### Page 3 (manual page 109) (OCR)

```text
R257 TURRET
The R257 Studio Turret is designed to provide the following functions from a studio or a location away from the control room where the console is located: 1_ external control of the channel ONIOFF of an input module 2 provide talkback control from the studio to the control room by activating the external cue 3 allow the announcer to select one of eight program sources assigned to the studio 4 provide headset drive 5. control the program level fed to to the studio speaker system:
Control communication between the turret and console is via a balanced RS244/485 data pair. The R257 can be programmed to control any input channel's ONIOFF oe CUE control and may be set to parallel either the studio or studio 2 program source selector on the on the console's R204 Studio Monitor Module.
The unit is powered directly from A.C. mains and connects to the console using a 25 conductor cable terminated on DB25 connectors_
```


### Page 4 (manual page 110) (OCR)

```text
PROGRAMMING THE R257 TURRET
Each module (channel) slot in an RZK audio console has its' unique binary coded address_ The channel slots are coded (from left to right) as follows:
MODULE SLOT ADDRESS FOR R2KI12
Position No
Function
Decimal Address
Binary Address
Input or 8x2 Selector Module 16
1 0 0 0 0
2
Input or 8x2 Selector Module
17
1 0 0 0 1
3
Input Module
18
1 0 0 1 0
4 5
Input Module
19
1 0 0 1 1
Input Module
20
1 0 1 0 0
6
Input Module
21
1 0 1 0 1
7
Input Module
22
1 0 1 1 0
8
Input Module
23
1 0 1 1 1
9
Input Module Input Module
24
1 1 0 0 0
10
25
1 1 0 0 1
11
Input or 8x2 Selector Module 26
1 1 0 1 0
12
Input or 8x2 Selector Module 27
1 1 0 11
21
Program Master Module Control Room Monitor
28
1 1 10 0
22
29
1 1 1 0 1
23
Studio Monitor Utility Module
30
1 11 1 0
24
31
11111
```


### Page 5 (manual page 111) (OCR)

```text
MODULE SLOT ADDRESS FOR R2KI2O
Position Function No_
Decimal Address
Binary Address
Input or 8x2 Selector Module 8
0 1 0 0 0
2
Input or 8x2 Selector Module 9
0 1 0 0 1
3
Input Module Input Module Input Module
10
0 1 0 1 0
4
11
0 1 0 1 1
5
12
0 1 1 0 0
6 7
Input Module
13
0 1 1 0 1
Input Module
14
0 1 1 1 0
8
Input Module Input or 8x2 Selector Module
15
0 1 1 1 1
9
16
1 0 0 0 0
10
Input or 8x2 Selector Module 17 Input Module 18
1 0 0 0 1
11
1 0 0 1 0
12
Input Module 19 Input Module 20 Input Module 21 Input Module 22 Input Module 23 Input Module 24 Input Module 25 Input or 8x2 Selector Module 26
1 0 0 1 1
13
1 0 1 0 0
14
1 0 1 0 1
15
1 0 1 1 0
16
1 0 1 1 1
17
1 1 0 0 0
18
1 1 0 0 1
19
1 1 0 1 0
20
Input or 8x2 Selector Module 27 Program Master Module 28 Control Room Monitor 29
1 1 0 1 1
21
1 1 1 0 0 1 1 1 0 1
22
23
Studio Monitor
30
1 111 0
24
Utility Module
31
1 1 1 11
```


### Page 6 (manual page 112) (OCR)

```text
MODULE SLOT ADDRESS FOR R2KI28
Position Function No_
Decimal Address
Binary Address
Input or 8x2 Selector Module Input or 8x2 Selector Module
0 0 0 0 0
2
0 0 0 0 1
3
Input Module
2
0 0 0 1 0
4
Input Module Input Module
3
0 0 0 1 1
5
4 5
0 01 0 0
6
Input Module
0 0 1 0 1
7
Input Module
6
0 0 1 1 0
8
Input Module
7
0 0 1 1 1
9
Input or 8x2 Selector Module 8 Input or 8x2 Selector Module 9
0 1 0 0 0
10
0 1 0 0 1
11
Input Module
10
0 1 0 1 0
12
Input Module Input Module Input Module
11
0 1 0 1 1
13
12
0 1 1 0 0
14
13
0 1 1 0 1
15
Input Module
14
0 1 1 1 0
16
Input Module
15
0 1 1 1 1
17
Input or 8x2 Selector Module
16
1 0 0 0 0
18
Input or 8x2 Selector Module 17
1 0 0 0 1
19
Input Module Input Module
18
1 0 0 1 0
20
19
1 0 0 1 1
21
Input Module Input Module
20
1 0 1 0 0
22
21
1 0 1 0 1
23
Input Module Input Module
22
1 0 1 1 0
24
23
1 0 1 1 1
25
Input Module Input Module
24
1 1 0 0 0
26
25
1 1 0 0 1
```


### Page 7 (manual page 113) (OCR)

```text
27
Input or 8x2 Selector Module 26
1 1 0 1 0
28
Input or 8x2 Selector Module 27
1 1 0 1 1
29
Program Master Module Control Room Monitor
28
1 1 1 0 0
30
29
1 1 1 0 1
31
Studio Monitor
30
1 1110
32
Utility Module
31
1 1111
To assign the Turret to control the channel on and channel off functions associated with a particular input channel we use the binary coded address shown in bold in the above table_
The eight program select buttons are used to program the Turret_ The binary coded address for the input channel is set by using the #1 (LSB) to #5 (MSB) pushbuttons of the studio program selector. The #8 pushbutton is used to assign the studio, OFF Studio and ON Studio 2_
NOTE: If two turrets are used simultaneously with the same console it is imperative that they be assigned to different control ports
Pushbutton #1
Pushbutton #2
Pushbutton #3
Pushbutton #4
Pushbutton #5
Pushbutton #8
LSB 8ff On =
MSB (16) Off = 0 On =
Studio Select Off Std.
(2) Off = 0 On =
(4_ Off On =
(8) Off = 0 On =
On Std . 2
To put the Turret in the programming mode remove power from the Turret and make sure that the programming switch on the rear panel is in the "out" position i.e_ not depressed. Reapply power.
Once programming is complete depress the program button on the rear panel to exit the setup mode_
As a safeguard the Turret can only be put into the programming mode by removing power first:
```


### Page 8 (manual page 114) (OCR)

```text
g 2 8
1 1 5 2 2 1 d1
1
1
2
8 H 1 8 { 8 3
0 6 &
6 E 1
6 M
U
1 8I 0
```


### Page 9 (manual page 115) (OCR)

```text
1 1 2 1 8 8 1 8 8 1
1
5
2 $
2 $
8 8 1 2
2 $
2 $
6 1
9
3 3
1
1 8 {3 2 ?
0 38
2 3
3
0
18
3
I
{ 2
22
191_
2 3
8 g8 31
2
29
29
{ 8
1
2
8 g8
;

3
2?
1
18 18
1
```


### Page 10 (manual page 116) (OCR)

```text
I 1 2 2 8 1 8 2 4p 8 1 81
2
2
8 ?
332223 1 8 8 VOD 1 GND GND 22222822 28220028 RA
12
g 8 3
3
0
3 1 8 (0JoWLOI a87 1
6<20ow4 OI 888
8
222@28
277228
[
naho F?pF?
22F9
1
{9
2 08 4
68383368
68833368 88
6o3a

6o8a
1
4
```


### Page 11 (manual page 117) (OCR)

```text
8 4 8 2
1 5 2 8 I 24
6<ouoWLoI 8 jl?
6404947 a8] OI reo
293228
J2293228
7r
2229
Jorof?wf?
6daa8368 88
688a8858  %3
Eo88
1
%083
```


### Page 12 (manual page 118) (OCR)

```text
1a 1 2 5 6 8 1 84 188 88 2 1 2 8
Ish 1 8 080 2 1
"
1 8 2
2
1
1
2
28
2
2
2
2
Fn??22F228
Fn2?2pF228
8
8
2
2
3 2 2 2
0 3
3
1 8! V! 00 1
8 11 V<81 1
1
```


### Page 13 (manual page 119) (OCR, spell-checked: 1 words corrected)

```text
WARRANTY
AII Ward-Beck Systems Ltd: products are warranted against defective materials and workmanship for a period of one year from the date of shipment:
Ward-Beck Systems Ltd: will repair or replace, at its option and without charge , all said products or parts thereof which upon factory inspection prove to be defective during the warranty period. provided that:
The original serial numbers are intact and have not been tampered with
2
The purchaser shall return any equipment or parts thereof to Ward-Beck Systems Ltd: only after   obtaining prior authorization and   shipping instructions from the factory. (Ward-Beck Systems Ltd: reserves the right to inspect or repair equipment on the purchaser's premises)
3_
The purchaser assumes the obligation for all expenses in connection with the shipping and return of such goods, once authorization has been obtained
This warranty does not cover items normally considered expendable, such as fuses and lamps:
This warranty does not cover damages caused by misuse, accident, neglect, unauthorized alteration, repairby unauthorized personnel, or damage caused by an act of God, war; or civil insurrection:
In no event shall Ward-Beck Systems Ltd. be Liable for consequential damages_ Ward-Beck Systems Ltd. shall have the rights to final determination as to the application of this warranty. Ward-Beck Systems Ltd. reserves the right, at ay time and without notice , to make changes in its equipment; components, specifications or designs, as may be warranted by progress in state-of-the-art technology:
Ward-Beck Systems Ltd. reserves the right to make design changes, additions to, and improvements in its products, without obligation to install such revisions in products previously manufactured:
The warranty set forth herein is in lieu of all other warranties expressed or implied, including the warranties of merchantability and fitness_
WARD-BECK SYSTEMS LTD.
455 Milner Avenue, Unit 10, Toronto, Ontario MIB 2K4 V 416 335 5999 F 416 335 5202 Toll-Free 800 771 2556 Website: Ww ward-beckcom E-Mail: [e-mail removed]
```

<details><summary>As read by the OCR</summary>

```text
WARRANTY
AII Ward-Beck Systems Ltd: products are warranted against defective materials and workmanship for a period of one year from the date of shipment:
Ward-Beck Systems Ltd: will repair or replace, at its option and without charge , all said products or parts thereof which upon factory inspection prove to be defective during the warranty period. provided that:
The original serial numbers are intact and have not been tampered with
2
The purchaser shall return any equipment or parts thereof to Ward-Beck Systems Ltd: only after   obtaining prior authorization and   shipping instructions from the factory. (Ward-Beck Systems Ltd: reserves the right to inspect or repair equipment on the purchaser's premises)
3_
The purchaser assumes the obligation for all expenses in connection with the shipping and return of such goods, once authorization has been obtained
This warranty does not cover items normally considered expendable, such as fuses and lamps:
This warranty does not cover damages caused by misuse, accident, neglect, unauthorized alteration, repairby unauthorized personnel, or damage caused by an act of God, war; or civil insurrection:
In no event shall Ward-Beck Systems Ltd. be Iiable for consequential damages_ Ward-Beck Systems Ltd. shall have the rights to final determination as to the application of this warranty. Ward-Beck Systems Ltd. reserves the right, at ay time and without notice , to make changes in its equipment; components, specifications or designs, as may be warranted by progress in state-of-the-art technology:
Ward-Beck Systems Ltd. reserves the right to make design changes, additions to, and improvements in its products, without obligation to install such revisions in products previously manufactured:
The warranty set forth herein is in lieu of all other warranties expressed or implied, including the warranties of merchantability and fitness_
WARD-BECK SYSTEMS LTD.
455 Milner Avenue, Unit 10, Toronto, Ontario MIB 2K4 V 416 335 5999 F 416 335 5202 Toll-Free 800 771 2556 Website: Ww ward-beckcom E-Mail: [e-mail removed]
```

</details>


### Page 14 (manual page 120) (OCR)

```text
(no text found)
```

