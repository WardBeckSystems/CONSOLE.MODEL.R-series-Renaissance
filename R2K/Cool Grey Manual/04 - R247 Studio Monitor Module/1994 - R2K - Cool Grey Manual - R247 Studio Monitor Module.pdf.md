# 1994 - R2K - Cool Grey Manual - R247 Studio Monitor Module

Section of the R2K "Cool Grey" console manual (1994): pages 35–46 of the original 134-page package.

## Full text

### Page 1 (manual page 35) (OCR)

```text
WBS
Jection 4 | R247
```


### Page 2 (manual page 36) (OCR)

```text
(no text found)
```


### Page 3 (manual page 37) (OCR)

```text
R247
R247
STUDIO MONITOR MODULE
STUDIO 2
The R247 module provides studio monitoring and talkback selection for the console_ This module is equipped with an eight input; two output balanced stereo audio switcher and has two banks of 8 front panel switches for independent monitor selections for two studios. AIl audio connections are made via convenient pluggable screw terminal blocks.
The monitor outputs for studio 1 and 2 each have a front panel volume control and a talkback enable pushbutton: The talkback audio is fed internally via the R251 motherboard from the R248 to the R247. When talkback is enabled, the right monitor output is diminished by 2OdB and the talkback audio is inserted at full level. The talkback audio may also be enabled externally via the R248. The monitor outputs may be muted by the mute buses A_ B or C on the console. Shorting jumpers on the main circuit board allow for easy configuration of this feature_
Studio 1 and 2 talkback controls are jumper selectable for input or output signals_ the jumper is set for an input; the R247 will accept signals from the R248 external talkback controls The status of the R248 external talkback controls' status will be displayed on the tallies of the studio1/2 buttons respectively: If the jumper is set for an output; the R247 will read the studio1 and 2 pushbuttons and the send their control output signals to the R248 utility module_
STUDIO
STUDIO STUDIO 2 ~TALK-BACK
```


### Page 4 (manual page 38) (OCR, spell-checked: 1 words corrected)

```text
R247 PROTOCOL
The R247 is connected to an internal RS485 serial communications bus_ The serial bus is accessible from the RS422 serial port on the R248 utility module; the R248 controls the RS485 bus Each input module position has a unique 5 bit address (0-27) which is read from the console motherboard while the studio monitor address is always 29. The protocol is a two byte protocol and is defined below; all commands must be 2 bytes. The R247 will respond to all commands by returning its status as detailed below  Polling is accomplished by sending a command with the take bit cleared.
Ist byte Address Byte
1XXX XXXX
always one for address byte_ X - Spare XXXXXX =01 1101 Binary module address 29
Znd byte Command Byte
OXXX XXXX
always zero for command byte always one for command byte X - spare X take
X -studio211 X - in2 X - ini X -in
Commands
When take bit is set input specified by binary number in2-inO is selected. When studio 211 is set studio 2 is selected, when clear studio is selected. The R247 always responds with the status of the studio last addressed:
```

<details><summary>As read by the OCR</summary>

```text
R247 PROTOCOL
The R247 is connected to an internal RS485 serial communications bus_ The serial bus is accessible from the RS422 serial port on the R248 utility module; the R248 controls the RS485 bus Each input module position has a unique 5 bit address (0-27) which is read from the console motherboard while the studio monitor address is always 29. The protocol is a two byte protocol and is defined below; all commands must be 2 bytes. The R247 will respond to all commands by returning its status as detailed below  Polling is accomplished by sending a command with the take bit cleared.
Ist byte Address Byte
1XXX XXXX
always one for address byte_ X - Spare XXXXXX =01 1101 Binary module address 29
Znd byte Command Byte
OXXX XXXX
always zero for command byte always one for command byte X - spare X take
X -studio211 X - in2 X - in1 X -in
Commands
When take bit is set input specified by binary number in2-inO is selected. When studio 211 is set studio 2 is selected, when clear studio is selected. The R247 always responds with the status of the studio last addressed:
```

</details>


### Page 5 (manual page 39) (OCR)

```text
3 7 8
d 22 3 5 3 8 8 3 6 EE E E1 EFF { 8 3 EFE 3 J 8 16 8 1 Hi % E2 89 e g 9 89 2Je 8 89 5: @
81 I8 81 JHal 7 53 EE 5V5 5 EE 22 28 Fl 3 8 5 25/5 2/5/5 8 5 815/5 3/5/5 3/5/5 3/5/5l2/5 5
```


### Page 6 (manual page 40) (OCR)

```text
01 0 4 W
0 MV
1 8 8 h 3 E2H1 1 Ibal
# 5 W
0 5$ 00
Cw
Cw
Cw
Cw
6 {
J
1 1
1 I
W [J WI 1 { 7 p
7
1
1 V 91
1
1
I
01 I 3
73
52 5 % 5 5 5 % E hi 7 1 { 1 1 1 1 1
2 2
```


### Page 7 (manual page 41) (OCR)

```text
8 8
1 8 6 2 1 2 01 1 88 1 Rx 85 8n {<00 1 8x 8F Rr {<00 1 Rx ?7 Av {<o0 1 Rx e7 8R 4 0 1 5
;1
310
;

i8 1
1
1
7
7 IZ
2 3
1 3
9
Rx 87 8N {<00
Rx 87 8N {<20
87 P5 8N {*o0
85 85 RR { (00
1
1 8
1
1
6
1
6
31
8
F
;
 3 €
1
1
1
```


### Page 8 (manual page 42) (OCR, spell-checked: 2 words corrected)

```text
8 8
1 { 8 2 0 2 01 7 88 7 8r 87 8r {<mo 1 Rx 87 87 {<o0 1 8x 87 8n {<o0 L 8x ?7 8N {too 1 3
;
1
I8 1
;
"
18 8
9 1
5 I
5 7
3 1
6 7
4
8
R* 87 8R { oo
Rk 8; 8r {*00
8x ?7 8r {too
Rx ?7 RN {<o0
L 9
1
1
I: ;
1
1
1
5 1
5 7
3 1
1 38
7
8
L
```

<details><summary>As read by the OCR</summary>

```text
8 8
1 { 8 2 0 2 01 7 88 7 8r 87 8r {<mo 1 Rx 87 87 {<o0 1 8x 87 8n {<o0 L 8x ?7 8N {t00 1 3
;
1
I8 1
;
"
18 8
9 1
5 I
5 7
3 1
6 7
4
8
R* 87 8R { oo
Rk 8; 8r {*00
8x ?7 8r {t00
Rx ?7 RN {<o0
L 9
1
1
I: ;
1
1
1
5 1
5 7
3 1
1 38
7
8
L
```

</details>


### Page 9 (manual page 43) (OCR)

```text
0 0
8
2 3 0
% 2
8 1 8 07 8 83 1 7 8 5 1 3 ; 1| 8 3 2 0 2 Cw 1 1 1 88 7 05 0 8 8 1 2 7 8 58
55 89 83 3  L 4 3
8
1 3 8 3 6
3
2 }ab 1
R 97 RN 1 {U 1 3
8x 87 8N {<eo 3 1
83 33 53 33 8 } 1 BL 1
8
Rx 87 RR {<o0 1
8x ?7 8r
400
1
8
0
9
1
```


### Page 10 (manual page 44) (OCR)

```text
8 1 8 8 1 6 2 2 1 88 1 1 5 ?
Judic
68338363 98 2 3l_
68838868 %8 6od 3 }
68838868 38 Go89 3 /
8 &
1 3 &
1 3
1 2
1 1
2 1
A
 2
22222? 3 8 8 VOD 3 1L CND GNC 22222222 eggggg28
2
1 : 8 E J ] 9 1 2
3 2
0 8 1 
1 6
24
82
3
1 2
2
2 0
2 3
8 9
002 97827
1
3 2
3
]
2 8
3 1
3 1
3
T
8 1 
29 #L
0
1
2 &
1
23
7
"
 3
3
1
```


### Page 11 (manual page 45) (OCR)

```text
8 8
E
1 { Jl 6 2 I 88 1
{Ls8a33883 83 {
{' i
IB;
k
8
8
7
(muOWLOI 4
en
1 Jmr
5 68888868 83 1
1 Bt Bi Bx B; Bt Bt B;
7
%
K
B
31
8
G<ooow
323 3 1
1
```


### Page 12 (manual page 46) (OCR)

```text
(no text found)
```

