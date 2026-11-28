# 1994 - R2K - Cool Grey Manual - R248 Utility Module

Section of the R2K "Cool Grey" console manual (1994): pages 47–56 of the original 134-page package.

## Full text

### Page 1 (manual page 47) (OCR, spell-checked: 1 words corrected)

```text
WBS
Section 5 R248
```

<details><summary>As read by the OCR</summary>

```text
WBS
Uection 5 R248
```

</details>


### Page 2 (manual page 48) (OCR)

```text
(no text found)
```


### Page 3 (manual page 49) (OCR, spell-checked: 1 words corrected)

```text
R248
R248
UTILITY MODULE
The R248 Utility Module serves as a "catchall" module for various console functions_ It houses the drive amplifiers for the console headset; cue speaker, timer driver and controls,and system settings recall. The R248 also contains the RS422/485 interface circuitry that facilitates serial data communications between the console and an external device. The standard version of the R248 contains software that is intended to communicate with Ward-Becks R257 series studio turrets  The studio turrets are addressable and are polled by R248 via its RS422 port_ Control information from the turrets is transferred to the internal RS485 bus on the console: Consult factory for other control options
RECALL
CUE
Front panel accessible features include the headphone level and jack, timer controls (please refer to the detailed timer control description) , cue level control, auto cue and mute indicator and four programmable system settings recall buttons_ The R248 is slot specific and is located in the most right hand module slot on all R2K series consoles_ Via the internal console serial bus, the R248 can transport control and tally information between console modules such as the inputs (R241 to 244) , R246,R247,R24gand an external device operating with appropriate communications protocol:
AUTO
MUTE
LOAD
TIMER CONTROLS
RESET (SEC)
The LED in the STOPIRESET control serves to indicate the  following states: 1) LED is extinguished means that the timer is running 2) LED is illuminated means that the timer has been stopped or reseted. Pushing the timer button while the LED is illuminated will cause the timer to reset: The timer will reset to 0.00.00 unless the DOWN button is activated and a preset time has been loaded for the timer, in which case the timer will reset to the pre-loaded value_
DOWN HR
START STOP MIN
STARTISTOP Pressing the START button will initiate the count: The timer will (MIN ) resume counting up or down (if the DOWN button is active) from the displayed time. While the timer is counting the START LED is lit while the STOPIRESET LED is extinguished_
RESET SEC
DOWN (Hr)
The DOWN button can only be activated while the timer is stopped. Pressing the DOWN button will preset the timer to count down from the displayed time the next time the START button is pushed.
LOAD
The LOAD button can only be activated if the timer is stopped. Pressing the LOAD button will cause the function of the STOPIRESET_ START and DOWN to change to (SEC) seconds preset; (MIN) minutes preset and (HR) hour preset, respectively: After the LOAD button is pressed using the (SEC),(MIN) and (HR) buttons, a preset time can be entered. When the LOAD button is active, the  display will  flash and time will   increment from the displayed value_
~HEADPHONE-
```

<details><summary>As read by the OCR</summary>

```text
R248
R248
UTILITY MODULE
The R248 Utility Module serves as a "catchall" module for various console functions_ It houses the drive amplifiers for the console headset; cue speaker, timer driver and controls,and system settings recall. The R248 also contains the RS422/485 interface circuitry that facilitates serial data communications between the console and an external device. The standard version of the R248 contains software that is intended to communicate with Ward-Becks R257 series studio turrets  The studio turrets are addressable and are polled by R248 via its RS422 port_ Control information from the turrets is transferred to the internal RS485 bus on the console: Consult factory for other control options
RECALL
CUE
Front panel accessible features include the headphone level and jack, timer controls (please refer to the detailed timer control description) , cue level control, auto cue and mute indicator and four programmable system settings recall buttons_ The R248 is slot specific and is located in the most right hand module slot on all R2K series consoles_ Via the internal console serial bus, the R248 can transport control and tally information between console modules such as the inputs (R241 to 244) , R246,R247,R24gand an external device operating with appropriate communications protocol:
AUTO
MUTE
LOAD
TIMER CONTROLS
RESET (SEC)
The LED in the STOPIRESET control serves to indicate the  following states: 1) LED is extinguished means that the timer is running 2) LED is illuminated means that the timer has been stopped or reseted. Pushing the timer button while the LED is illuminated will cause the timer to reset: The timer will reset to 0.00.00 unless the DOWN button is activated and a preset time has been loaded for the timer, in which case the timer will reset to the pre-loaded value_
DOWN HR
STARTI STOP MIN
STARTISTOP Pressing the START button will initiate the count: The timer will (MIN ) resume counting up or down (if the DOWN button is active) from the displayed time. While the timer is counting the START LED is lit while the STOPIRESET LED is extinguished_
RESET SEC
DOWN (Hr)
The DOWN button can only be activated while the timer is stopped. Pressing the DOWN button will preset the timer to count down from the displayed time the next time the START button is pushed.
LOAD
The LOAD button can only be activated if the timer is stopped. Pressing the LOAD button will cause the function of the STOPIRESET_ START and DOWN to change to (SEC) seconds preset; (MIN) minutes preset and (HR) hour preset, respectively: After the LOAD button is pressed using the (SEC),(MIN) and (HR) buttons, a preset time can be entered. When the LOAD button is active, the  display will  flash and time will   increment from the displayed value_
~HEADPHONE-
```

</details>


### Page 4 (manual page 50) (OCR)

```text
PROGRAMMABLE CONFIGURATION RECALL FUNCTION
The programmable configuration recall function allows for system settings to be saved and recalled with the push of & button: There are four buttons on the front panel which allow for four system settings to be saved and restored:
Saving the System Settings
When SW5-1 is the ON position or a closure to ground is detected on the positive terminal of A8, the save feature is enabled. To save the current system settings, simply press and hold one of the recall buttons for approximately 10 seconds_ Then all recall buttons will illuminate indicating that the reading of the system settings has begun. Release the recall button: The system settings have been saved when all the recall leds have extinguished: The current system settings will be assigned to the recall button that was pressed and held; therefore allowing for four (4) different settings to be Stored_ If SW5-1 is the OFF position, the save feature is disabled.
NOTE: A closure to ground on the positive terminal of A8 overrides the SW5-1_
Recalling the_System Settings
When SW5-1 is the ON position, simply press the recall button that has the system settings that are to be recalled. Once pressed, the recall button led will stay illuminated. Once the settings have been restored, the recall button led will extinguish_ When SW5-1 is the OFF position, press and hold one of the recall buttons for approximately 10 seconds, the recall button will stay illuminated. Release the recall button:. Once the setting have been restored, the recall button led will extinguish
CLOCK SETTING CONTROLS
The R248 module embeds the time of day in the timer display serial code for installations that do not have time code available: To use this feature you must ensure that the timer serial code output is connected to the time code input at the R248 module position.
When the timer is stopped, pressing and holding the LOAD button for about 5 seconds will cause the CLOCK SETUP MODE to start The timer will display dashes (~ _ once the set time mode is entered. When you are in the mode you can set the time of day in the same manner as setting the timer except that the seconds button will reset the seconds to zero. To exit the CLOCK SETUP MODE press the LOAD button:
CONTROL OUTPUTS
When SW5-2 is in the OFF position and the R247 module is set to OUTPUT then the CONTROL OUTPUT 3 is TB1 and CONTROL OUTPUT 4 is TB2 and terminal B3 is not used.
```


### Page 5 (manual page 51) (OCR, spell-checked: 1 words corrected)

```text
6 I 8# M 0 2 8 E 8 8 Hi 3 85 1 ; 1 1 il 12 5? 1 2# e 06H 8 1 0 2 25 22 Liz
3 7 1
7 I 2
0 3 898 323 38 Jg8 3 3 5158 8 16 8 I Bi Ji EE Ii 3 { H 20 Hi 2 6 1 E Ji Bi 4 8l F 8 [ 212
I1 06 24 58 % e 20 E7 { 3 33 518 81 I 8 I6 Hl 3 H6 8 Bb 3 2 Fflla 88 2/43 3 Hi g/e/z ele Fe
```

<details><summary>As read by the OCR</summary>

```text
6 I 8# M 0 2 8 E 8 8 Hi 3 85 1 ; 1 1 il 12 5? 1 2# e 06H 8 1 0 2 25 22 Iiz
3 7 1
7 I 2
0 3 898 323 38 Jg8 3 3 5158 8 16 8 I Bi Ji EE Ii 3 { H 20 Hi 2 6 1 E Ji Bi 4 8l F 8 [ 212
I1 06 24 58 % e 20 E7 { 3 33 518 81 I 8 I6 Hl 3 H6 8 Bb 3 2 Fflla 88 2/43 3 Hi g/e/z ele Fe
```

</details>


### Page 6 (manual page 52) (OCR)

```text
e 4 8 1 2 Eg; Eg; %g2 4Z8 ! 2 G 1 28 J8 2 6 1 1'0 8 8 < Ju 20 S L+? 5 8 8 @ 8 6 9+3 2  8 1"0 3 8 6 2 3 { 2 2g0 0 6+3 2 2 1 2 8/E tzKH 8+3 3 L 380 8 6 222 3 8 828 2 6 g8 9 28 1"0 623 3 M 1+3 40K 38 0 2 1"0 853 2 19? 28 0+3 1'0 8 228 053 1"0 1*0 M E98 8 Y0z ! 2 88 2 38 3 2 5 1 2 ; ;
8 6
#28
MJ 25
M) 0 20
R 228 38 2 2 8 8
3
R
8
2 !8 < E+3 e0  #La 98 78 3
232
<
238 8/3 % 1 8 7 9 s8 9 @ E 8 2
28 06 706 1 894
Eg2
18 <2 &e 8
Jg
JOf
z38
2 232 {zz eg8 2 
{ 3 3
2 3 5 03
&05
I33
```


### Page 7 (manual page 53) (OCR)

```text
E 2 8 9 ! 1 8 Hi 65 8 2 I 8 3 2 1 2 4 8 2 1
[
8 [ 1
8888
6
2 Fx 8 8 16 Jin- 8 2 2-/8 82= 3 ;
8
8
?
ZSL6NNt
Zserit 3
5+
=82
828 3 88 628
0 0 0 0 0 0 0 3 3 0 0 1 0 1 1
1
: 1
+1 8 2
4
2 2
8
0 $ 3 $ 8 $ 8 $ 0 0 0 0 0 0 0
a+& #1
222222 8 8 8 aNin Le aN9i ; 82222828 22222828
228 5 ;E 2 4 8 8 8 8 4F A
XO[
Lgy
1z2 ama R
2
22 812 613 46 46 89/Lb 59/ Lv ~ 2 2 1
#
8
I6
```


### Page 8 (manual page 54) (OCR)

```text
e 2 4 IF7 8 Hu 5 2 2 1 3 3 2 1 2 0 8 3 1 EzJ 46 59/L+ 3 1
2
2
2
Ial 8 2 E8 { 1 : 2 # 8 4
2 2
Q
988
285 s8& 828
623
dLz ; +823
@@dddddd Webdddd
dLz
65
Fs9
82 33333 1 22444
8
22222222 22222222 22222822 77 3534 Jo4v Ja4v 1 JN? ON?A {5 p31 p31 88 0 e 23 H I 28 82e8 Eg @E 2_peegenee_ezezzeez 22828] GR Edl od @bppdb
8g2
Zo
ZEJ
SE/01
Zzj
X 2 2 22 1 0
SE/022
8
8 1
+
L lgv SMe 4 4 Q NlN X0 | 44 &4 XOL Xdi
1 6 8 1 Eg8
XOl
Liy
za Yoy
Xoi
3
Je] R
3
648 M Moi
3
1
844 Wv XOi
T8t3T5 [[ezep45n P?
3
```


### Page 9 (manual page 55) (OCR, spell-checked: 2 words corrected)

```text
e 2 8 8 IF7 8 Hu 5 8 I 3 L 1 4 6 2 L
1 2 8
0
8
1 8 2
1 2
1 8 2 0
8+ !#N
1
3

#ia
91 8
2 2 8e {} X xlxlx
2Jajaja {}} Xxxix
8
2 E 4 & < }2 Y ~lxix
1
1
1
IE A 1 1 6 Q
1 1 0 8 8 822 2 2 ~8 7 BB 6
2 1 
+
03
```

<details><summary>As read by the OCR</summary>

```text
e 2 8 8 IF7 8 Hu 5 8 I 3 L 1 4 6 2 L
1 2 8
0
8
1 8 2
1 2
1 8 2 0
8+ !#N
1
3

#ia
91 8
2 2 8e {} X xlxlx
2Jajaja {}} X Xxlx
8
2 E 4 & < }2 Y ~lxlx
1
1
1
IE A 1 1 6 Q
1 1 0 8 8 822 2 2 ~8 7 BB 6
2 1 
+
03
```

</details>


### Page 10 (manual page 56) (OCR)

```text
E 2 1 g IF 8 8i 5 8 2 I 8 8 8 1 2 4 3 3 L
Cunt@n @orfsp-yrept8rnr~aRE 88864r7,363827*Q7696*8666688 953v03 {pnjpn
@pnp @mdd 0bb Ep pm @ npd
T 9292 225 9s2703 onipN}
28f;6358936;r6r86889=
525393548558
```

