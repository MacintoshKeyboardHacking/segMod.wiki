  
## GT3 Hardware, GT3_VCU_V3 (20250206)  
the flash chip, PY25064HA, is directly connected to the AT32 series MCU, and  
can be read in-circuit by pulling the RESET pad to GND (needed to tri-state the SPI CLK)  
https://www.puyasemi.com/download_path/数据手册/Flash/PY25Q64HA_Datasheet_V1.9.pdf  
  
SWD test pads for 3.3v, reset, swd, swck are labeled  
  
### control cable  
6-pin julet in stalk to 8-pin connector on dash  
  
### connector on VCU
color|label|label|color  
-|-|-|-  
black|G|X|  
blue|12D|X|  
white|KEY|12C|red  
green|CAN-L|CAN-H|yellow  

(if using an extension cable or header, colors will be different)  
  
red (12C) wire is switched and turns off when the vehicle is resting.  
blue (12D) wire provides power to the VCU, stays on while resting, turns off when the vehicle is in deep-sleep.  
  
white (KEY) wire is pulled to ground by the power button, pulled to full battery voltage (~80 volts) via 100k when vehicle is off.  
volt|state  
-|-  
3.2|dashboard is on  
76|dashboard is off  
16|vehicle is in deep-sleep  
  
(this "deep-sleep" reading might have just been capacitor? needs retest)  
  
*********************
## G3/F3 Hardware, G3F3_VCU_PVT_V1 (20241119)  
  
U1 flash  
U2 Artery AT32F415CBT7  
  
U3 (8)  
U4 (6) JWPEJ * 4735K   <=- ?  
U5 (5)  
  
U6 (6) JWH5J * 4U24E		JOULWATT  
U7 IMU?  
U8 (8)	NS8002	audio amp  
  
      
*********************
## ZT3 Hardware, ZT3_VCU_PVT_V3 (20241107)  

AT32 CPU  
SPI flash  
1044AV CANbus interface  
TM1629A LED control driver  
  
*********************
## Registers  
(updates... see also myBLE4/xregs.h)  
The basic layout is each ECU has an address space of 256 16bit registers.  Some data values are wider (ie: serial number) and span multiple registers.  Many registers can only be set to "in range" values, or are used to trigger functions.  An interesting (readonly) group are the "FunDisplayBool" series; these are read by the official app to control access to scooter features.  ie:  

```
const byte VCU_FunDisplayBool = 0x1B;
const byte VCU_FunDisplayBool_AutoHeadlight = (1 << 14);  // app
const byte VCU_FunDisplayBool_BrakeFlash = (1 << 13);     // app: brake flashing
const byte VCU_FunDisplayBool_DisableRace = (1 << 4);     // app, disable race speed mode?
const byte VCU_FunDisplayBool_TCS = (1 << 3);             // app
const byte VCU_FunDisplayBool_Location = (1 << 1);        // app: vehicle location
const byte VCU_FunDisplayBool2 = 0x30;
const byte VCU_FunDisplayBool2_CanDisableWalk = (1 << 15);    // app: can disable walk speed
const byte VCU_FunDisplayBool2_ShowLabs = (1 << 13);          // app: show labs
const byte VCU_FunDisplayBool2_DisableZeroStart = (1 << 12);  // app: disable zero start
const byte VCU_FunDisplayBool2_SignalSound = (1 << 5);        // app: Direction Indicator sound
const byte VCU_FunDisplayBool2_ShowLabsSABS = (1 << 1);       // app: show labs SABS

const byte VCU_FunDisplayBool3 = 0x31;                 // airlock
const byte VCU_FunDisplayBool3_DashData = (1 << 14);   // app: temp, power, time datas
const byte VCU_FunDisplayBool3_FoldPwrOff = (1 << 1);  // app: Power off after Folding

const byte VCU_FunDisplayBool5 = 0x33;
const byte VCU_FunDisplayBool5_PushAssist = (1 << 5);      // app: Uphill Push Assist
const byte VCU_FunDisplayBool5_ControlAssist = (1 << 4);   // app: Control Recapture Assist
const byte VCU_FunDisplayBool5_UphillAssist = (1 << 3);    // app: Uphill Acceleration Assist
const byte VCU_FunDisplayBool5_TerrainAssist = (1 << 2);   // app: Uneven Terrain Throttle Assist
const byte VCU_FunDisplayBool5_DownhillAssist = (1 << 0);  // app: Downhill Deceleration Assist
```
  
***********  
## Subscribed Parameters (not ZT3)  
  
Pretty much all the infomation on the display is received this way; this area needs much research.  In the myBLE code, I build an array keyed on the subscription packet "variables" so it's easy to reference the data values.  Unfortunately for ZT3 owners, this functionality does not appear to be implemented since the LED display is driven directly by the VCU.  
  
The VCU (0x16) will respond only to a packet from TFT (0x23); a WRITE to 0xfd containing an arbitrary number (0x01) followed by desired update frequency (0x0a by default, = ~5 updates/sec).  Then it's a repeating series of 32bit "parameter" and "width" of response (ie: 16/8/4/1 bits).  

The VCU then starts streaming values, in the form of a "*fake*" WRITE_NR to TFT register 0xfe.  
        16:23 fe=01 00 00 1b 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 66 00 00 00 c8 06 00 00 53 53 53 00 04 00 fa 00  
  
anyway, check x3defs.h for the latest.
```
// 16bits
const unsigned long SUB_Watts = 0x7e765289;    // f3 watts (2e: 05)
const unsigned long SUB_DistRemain = 0xddaa7a89;  // max 3 digits fit GT3
const unsigned long SUB_TripDist = 0xac440ac5;    // 1 mile on GT3, .1 miles on G3/F3
...
const unsigned long SUB_a3ddd1ac = 0xa3ddd1ac;  // "00 01"=overspeed
const unsigned long SUB_Speed = 0x6fe56c44;
...
const unsigned long SUB_Boost = 0x9c9b65e4;
const unsigned long SUB_229a0092 = 0x229a0092;  // "01 00"=bumpy?
...
// 8bits
const unsigned long SUB_BatteryPct = 0xa4f6d064;
const unsigned long SUB_EcoBattery = 0x616a4512;
...
// 4bits
const unsigned long SUB_Charging = 0x8689b2da;
const unsigned long SUB_GearMode = 0x7e0124a1;
const unsigned long SUB_ShutdownTimer = 0xf8f9cb4b;
const unsigned long SUB_Headlight = 0xa2bc1d75;
// flags
const unsigned long SUB_2WD = 0x42416f9f;
const unsigned long SUB_SABS = 0x17b28d98;
const unsigned long SUB_SDTC_DIS = 0xcfbc0a29;  // maybe opposite G3 vs GT3?
const unsigned long SUB_ODO_TRIP = 0x88e7bacc;
const unsigned long SUB_IMPERIAL = 0x0c99e9e5;
const unsigned long SUB_TCS_DIS = 0x1841e961;  // maybe opposite G3 vs GT3?
const unsigned long SUB_PARKED = 0x16b5a88a;
const unsigned long SUB_RBS = 0x70efd7b3;
const unsigned long SUB_IMPACTW = 0x751a2603;
const unsigned long SUB_ANTIBUMP = 0x06bfb039;
const unsigned long SUB_DOWNASST = 0x20e8263b;  // GT3Pro
const unsigned long SUB_UPPUSH = 0x7f1a2555;    // GT3Pro
const unsigned long SUB_HILLPARK = 0xf739712b;  // GT3Pro
const unsigned long SUB_ac4e646b = 0xac4e646b;  // GT3Pro
const unsigned long SUB_CRUISEC = 0x0086bd19;   // GT3Pro
const unsigned long SUB_EXT_BAT = 0x0c7d931a;   // GT3Pro
```


```
gt3pro vcu 1.2.0
5a a5 bb 23 16 02 fd 01 0a 89 52 76 7e 10 89 7a aa dd 10 c5 0a 44 ac 10 b3 d1 dd a3 10 b2 d1 dd a3 10 ad d1 dd a3 10 ac d1 dd a3 10 af d1 dd a3 10 44 6c e5 6f 10 ae 48 4a ad 10 9e f9 96 90 10 e4 65 9b 9c 10 92 00 9a 22 10 64 d0 f6 a4 08 12 45 6a 61 08 70 e0 e2 b3 08 8a 38 99 e7 08 da b2 89 86 04 a1 24 01 7e 04 4b cb f9 f8 04 75 1d bc a2 04 9f 6f 41 42 01 98 8d b2 17 01 29 0a bc cf 01 cc ba e7 88 01 e5 e9 99 0c 01 61 e9 41 18 01 8a a8 b5 16 01 b3 d7 ef 70 01 03 26 1a 75 01 39 b0 bf 06 01 3b 26 e8 20 01 55 25 1a 7f 01 2b 71 39 f7 01 6b 64 4e ac 01 19 bd 86 00 01 1a 93 7d 0c 01 37 af  
  
gt3pro vcu 1.2.2
5a a5 c0 23 16 02 fd 01 0a 89 52 76 7e 10 89 7a aa dd 10 c5 0a 44 ac 10 b3 d1 dd a3 10 b2 d1 dd a3 10 ad d1 dd a3 10 ac d1 dd a3 10 af d1 dd a3 10 44 6c e5 6f 10 ae 48 4a ad 10 9e f9 96 90 10 e4 65 9b 9c 10 92 00 9a 22 10 64 d0 f6 a4 08 12 45 6a 61 08 70 e0 e2 b3 08 8a 38 99 e7 08 da b2 89 86 04 a1 24 01 7e 04 4b cb f9 f8 04 75 1d bc a2 04 8f 12 db 46 04 9f 6f 41 42 01 98 8d b2 17 01 29 0a bc cf 01 cc ba e7 88 01 e5 e9 99 0c 01 61 e9 41 18 01 8a a8 b5 16 01 b3 d7 ef 70 01 03 26 1a 75 01 39 b0 bf 06 01 3b 26 e8 20 01 55 25 1a 7f 01 2b 71 39 f7 01 6b 64 4e ac 01 19 bd 86 00 01 1a 93 7d 0c 01 6c ad  
  
f3 vcu
                     01 0a 89 52 76 7e 10 89 7a aa dd 10 c5 0a 44 ac 10 b3 d1 dd a3 10 b2 d1 dd a3 10 ad d1 dd a3 10 ac d1 dd a3 10 af d1 dd a3 10 44 6c e5 6f 10 ae 48 4a ad 10 9e f9 96 90 10 e4 65 9b 9c 10 92 00 9a 22 10 a3 54 fa 8a 10 64 d0 f6 a4 08 12 45 6a 61 08 70 e0 e2 b3 08 8a 38 99 e7 08 da b2 89 86 04 a1 24 01 7e 04 4b cb f9 f8 04 75 1d bc a2 04 8f 12 db 46 04 03 26 1a 75 04 9f 6f 41 42 01 98 8d b2 17 01 29 0a bc cf 01 cc ba e7 88 01 e5 e9 99 0c 01 61 e9 41 18 01 8a a8 b5 16 01 b3 d7 ef 70 01 39 b0 bf 06 01  
```
  
  
###########  
## patterns (ZT3 unknown)  
some status isn't "clearly" communicated, it's seems only communicated by a sequence of this that that this, other that that this... here's some examples:    
  
abnormality alert, first touch  
	16:23 62=00 00  
	16:23 d3=08 00 00 00  
	16:23 d3=08 00 00 00  
	16:23 62=00 00  
  
touched again, soon after, warning display  
16:23 62=00 00  
16:23 62=00 00  
16:23 25=05 00  
16:23 25=05 00  
  
motion stopped:  
16:23 62=00 00  
16:23 d3=08 00 00 00  
16:23 d3=08 00 00 00  
16:23 d3=08 00 00 00  
16:23 62=00 00  
16:4 51=00 00  
16:4 51=00 00  
16:23 25=00 00  
16:23 25=00 00  
  
  
motion clear:  
16:23 25=00 00  
16:23 d3=08 00 00 00  
16:23 d3=08 00 00 00  
16:23 62=00 00  
  
  
*******************************************
## Sent Messages (not ZT3)  

With current 2026 firmware the TFT just displays whichever screen the VCU tells it to, selected by WRITEs to register 0x25.  However there is also realtime data being sent simultaneously through the subscribed parameters.  

     16:23 25=11-4-		display pattern unlock thing  
     16:23 3d=0-0-1f-d-6-12-	current time  
  
     16:04 51=2-0-		status=standby, locked    
     16:23 25=2-0-		dashboard: booting  
  
     16:23 25=1-0-		dashboard: booted, unlocked    

     16:04 51=1-0-		status=booted, unlocked  
  
     16:23 25=0-0-		dashboard: shutdown  
     16:04 51=0-0-		status=shutdown  
  
     16:23 60=0-0-		off  
     16:23 60=1-0-		left turn  
     16:23 60=2-0-		right turn  
  
     16:23 d5=4-0-		
     16:23 d5=1-0-		throttle when autopark!  
  
     16:23 d5=0-0-		brake... ready to drive engage!  
     16:23 d5=8-0-      	push a knob "not allowed"   
     16:23 d5=c-0-		cruise?  
  
     16:23 25=13-00-		(scheduled charging off?)  

************
## updates?
  
a lot of this is now "obsolete", best to refer to myBLE4/x3regs.h https://github.com/MacintoshKeyboardHacking/segMod/blob/main/myBLE4/x3regs.h or wherever the latest one is... derp.
  
## notes  
```
POC shell commands  
  
myBLE2/sendcmd.py 5aa5023e16790001002fff		turn scooter on, may need to send twice    
myBLE2/sendcmd.py 5aa5023e16790002002eff		turn off  
  
myBLE2/sendcmd.py 5aa5023e165600010052ff		completely break scooter?  
myBLE2/sendcmd.py 5aa5023e165600000053ff		? un-break scooter (turns on)  

``` 
  