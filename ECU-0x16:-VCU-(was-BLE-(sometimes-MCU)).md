  
## GT3 Pro Hardware, GT3_VCU_V3 (20250206)  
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
## ZT3/E3 Hardware, more info needed  
I found it interesting, ZT3 VCU pictures I've seen do not have an SPI flash chip...  
  
---------------------  

## Registers
  
everything below is "obsolete", best to refer to myBLE4/x3regs.h https://github.com/MacintoshKeyboardHacking/segMod/blob/main/myBLE4/x3regs.h


## notes  
```
POC shell commands  
  
./sendcmd.py 5aa5023e16790001002fff		turn scooter on, may need to send twice    
./sendcmd.py 5aa5023e16790002002eff		turn off  
  
./sendcmd.py 5aa5023e165600010052ff		completely break scooter?  
./sendcmd.py 5aa5023e165600000053ff		? un-break scooter (turns on)  

write:
../../myBLE2/sendcmd.py 5aa5 02 3f16 02 4b00005bff - resets charging

TX: 5a a5 02 3f 16 02 3d 00 00 69 ff  - turn on?

5a a5 02 3e 16 79 00 02 00 2e ff		off
5a a5 02 3e 16 79 00 01 00 2f ff		on

5a a5 02 3e 07 7a 00 00 01 3d ff		deep sleep
5a a5 00 07 3e fa 00 c0 fe			confirm


registers consistently slow to respond:
     16 TX: 5a a5 02 3f 16 02 49 05 00 58 ff
     19 TX: 5a a5 02 3f 16 02 5a 02 00 4a ff
     19 TX: 5a a5 02 3f 16 02 a5 00 00 01 ff
     20 TX: 5a a5 02 3f 16 02 c8 47 31 66 fe

0x4b not readable when off (no response)

     11 5a a5 02 23 16 02 84 01 00 3d ff 

    134 5a a5 02 23 16 02 2e 01 00 93 ff  HB "phase"
    147 5a a5 02 23 16 02 2e 00 00 94 ff  HB "phase"

``` 
  
## Registers  
(update: see also myBLE4/xregs.h)  
  
     3e:16 1c=     - activated           				.... 1... .... ....  

     3e:16 1d=19-09- abnormality alert off				0... .... .... ....  
     3e:16 1d=19-89- abnormality alert on				1... .... .... ....  
     3e:16 1d=19-81- direction indiciator sound off		.... 0... .... ....  
     3e:16 1d=19-89- direction indicator sound on		.... 1... .... ....  
     3e:16 1d=19-81-85 GT3 turbo per SHU        		.... .1.. .... ....  
     3e:16 1d=9d-88-? set digital code lock 0001		.... .... 1... .... ?  
     3e:16 1d=1d-88-? set combination lock				.... .... 0... .... ?  
     3e:16 1d=39-89- park on slope on					.... .... ..1. ....  
     3e:16 1d=19-89- park on slope off					.... .... ..0. ....  
     3e:16 1d=09-89- walk dis		         			.... .... ...0 ....  
     3e:16 1d=19-89- walk en		         			.... .... ...1 ....  
     3e:16 1d=       imperial		                 		.... .... .... 1...  
     3e:16 1d=       metric               				.... .... .... 0...  
     3e:16 1d=1d-89- locking function on				.... .... .... .1..  
     3e:16 1d=19-89- locking function off				.... .... .... .0..  
     3e:16 1d=19-89- TCS on								.... .... .... ...1  
     3e:16 1d=18-89- TCS off							.... .... .... ...0  
  
     3e:16 1e=21-0a- race mode enabled					.... ..1. .... ....  
     3e:16 1e=21-09- sport mode enable					.... ...1 .... ....  
     3e:16 1e=21-0b- S-ABS on							.... .... ..1. ....  
     3e:16 1e=01-0b- S-ABS off							.... .... ..0. ....  
     3e:16 1e=21-0b- app function tone on				.... .... .... ...1  
     3e:16 1e=20-0b- app function tone off				.... .... .... ...0  
  
     3e:16 1f=01-02- disable abn-alert after fold=on	.... ..1. .... ....  
     3e:16 1f=01-00- disable abn-alert after fold=off	.... ..0. .... ....  
     3e:16 1f=01-01- poweroff after folding: on			.... ...1 .... ....  
     3e:16 1f=01-00- poweroff after folding: off		.... ...0 .... ....  
     3e:16 1f=31-00- continue charging after time=on	.... .... ..1. ....  
     3e:16 1f=11-00- continue charging after time =of	.... .... ..0. ....  
     3e:16 1f=11-00- scheduled charging on				.... .... ...1 ....  
     3e:16 1f=01-00- scheduled charging off				.... .... ...0 ....  
     3e:16 1f=03-00- breathing taillight on				.... .... .... ..1.  
     3e:16 1f=01-00- breathing taillight off			.... .... .... ..0.  
     3e:16 1f=01-00- auto headlight on					.... .... .... ...1  
     3e:16 1f=00-00- auto headlight off					.... .... .... ...0  
  
     3e:16 49=01-0-	auto-poweroff after 1 minute  
     3e:16 49=1e-0-	after 30  
  
     3e:16 42=05-00-	start speed 3mph	(set in km/hr)  
     3e:16 42=00-00-	start speed 0mph  
  
     3e:16 70=00-00-	energy recovery disable  
     3e:16 70=01-00-	energy recovery weak  
     3e:16 70=02-00-	energy recovery standard  
  
     3e:7 82=50-00-!	charging limit 80%  
     3e:7 82=64-00-!	charging limit 100%  
  
     3e:16 5d=00-00-	brighter when braking  
     3e:16 5d=01-00-	flash when braking  
  
     3e:16 74=02-00-	alarm sensitivty high  
     3e:16 74=01-00-	alarm sensitivty standard  
     3e:16 74=00-00-	alarm sensitivity low  
  
     3e:16 47=05-00-!	set eco=3mph  
     3e:16 47=19-00-!	set eco=16mph  
  
     3e:16 48=50-05-!	set sport mode=3mph  
     3e:16 48=50-32-!	set sport mode=31mph  
     3e:16 48=05-32-!	set race=3mph  
     3e:16 48=50-32-!	set race =50  
  
  
     3e:16 61=01-00-!	set digital code lock 0001  
     3e:16 1d=9d-88-	set digital code lock 0001  
     3e:16 71=86-68-0-0-set pattern code lock LRRL  
  
     23:16 d2=d-0-	ambient light level sensor  

     16:55 = battery %  
     16:57 = throttle?  00 00 > b4 01   (0x01b4)  
     16:5a = drive mode (01=walk, 02=eco, 03=sport, 04=race)  
  
     16:5e-5f: ?? 0? ?? 0?  
  
     16:62 xx xx (ride timer that stops sometimes (when parked?))  
     16:63 xx xx (ride timer that doesn't stop)  
     16:66 xx xx ?? ?? (larger counter, absolute timer?)  
  
     16:68 xx xx ride timer starts 0  
     16:69 xx xx faster ride timer starts 0  
     16:6a xx xx mid speed timer starts 0  
     16:6b 04/0e/18 01 -  
  
     16:da-df (12 bytes) Sharkboy-J's fix_vcu reports this location as "the key"  
  
     17: reported VCU version
     62: 32bit ride time?
     64: 32bit power time
     69: 32bit? ride time? counting up

     6b: temp c * 10
     d2: light sensor level from BLE

  

  
3e<16 18: 0e 02  04 01  00 00  0f 60 [32 08] 0d 89  21 0b [01 00]  
3e<16 18: 0e 02  04 01  00 00  0f 60  32 08  0d 89  21 0b  41 00  
  
3e<16 f8: 00 00  00 00 [10 b9] 05 00  00 00  00 00  00 00 [71 b3]  
3e<16 f8: 00 00  00 00  30 d4  05 00  00 00  00 00  00 00  75 b3  
  
3e<16 50: 00 00  00 00  00 00  00 00  00 00  55 00  00 00  00 00  
3e<16 50: 00 00  00 00  00 00  00 00  00 00  11 00  00 00  0f 00  
3e<16 50: 00 00  00 00  00 00  00 00  00 00  11 00  00 00  1e 00  
  
3e<16 58: 00 00  00 00  01 00  00 00  00 00  01 00  9b 05  02 07  
3e<16 58: 00 00  00 00  04 00  00 00  00 00  01 00  ec 02  a7 03  
3e<16 58: 00 00  00 00  01 00  00 00  00 00  01 00  54 07  2a 09  
                       drivem  

3e<16 60: 00 00  00 00 [fa 16] 00 00 [57 1b] 04 00 [4d c5] 01 00  
3e<16 68:[40 00][f0 04][c6 04][dc 00] 00 00 [13 00] 00 00  00 00  
  


*******************************************
## Sent Messages  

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

## Subscribed Parameters  
  
here's how the stock BLE subscribes to realtime parameters. The only part I've really decoded is that the last field indicates the "width" of the response, 16 bit, 8 bit, down to nibbles and flags.  
  
foo=bytearray(b'\x5a\xa5\x??\x23\x16\x02\xfd\x01**\x0a'  
  
        +b'\x89\x52\x76\x7e\x10'    # HH - acceleration intensity?
        +b'\x89\x7a\xaa\xdd\x10'    # miles to zero in current mode  
        +b'\xc5\x0a\x44\xac\x10'   # trip distance?
        +b'\xb3\xd1\xdd\xa3\x10'   "00 00"
        +b'\xb2\xd1\xdd\xa3\x10'   "00 00"
        +b'\xad\xd1\xdd\xa3\x10'   "00 00"
        +b'\xac\xd1\xdd\xa3\x10'   "00 00"
        +b'\xaf\xd1\xdd\xa3\x10'   "00 00"
        +b'\x44\x6c\xe5\x6f\x10'    # MPH  
        +b'\xae\x48\x4a\xad\x10'   "00 05"
        +b'\x9e\xf9\x96\x90\x10'   "01 00"
        +b'\xe4\x65\x9b\x9c\x10'    # HH boostgauge (0xc8=200), LL 06 in 2wd race boost, 0 otherwise
                                    # LL is 0<>6 as HH is 0<>c8(100*2)....  "0100" (hh=1 ll=0): "enable boost fail"
        +b'\x92\x00\x9a\x22\x10'  
  
        +b'\x64\xd0\xf6\xa4\x08'    # battery percent bar  
        +b'\x12\x45\x6a\x61\x08'    # battery background gauge  
        +b'\x70\xe0\xe2\xb3\x08'    # battery percent ?  
        +b'\x8a\x38\x99\xe7\x08'    "00"
  
        +b'\xda\xb2\x89\x86\x04'    # H:charging (1=charging, 2=flash charging)
        +b'\xa1\x24\x01\x7e\x04'    # L:mode (1=walk, 2=eco, 3=sport, 4=race)  
        +b'\x4b\xcb\xf9\xf8\x04'    # H:1-f battery runs out "shutting down in ??"
        +b'\x75\x1d\xbc\xa2\x04'    # L:headlights (0=off, 1=low, 2=high, 3=auto low, 4=auto high, 5=auto mode (off))  
  
        ( +b'\x8f\x12\xdb\x46\x04'  # added in vcu 1.2.2 )  
  
        +b'\x9f\x6f\x41\x42\x01'  # 8 2wd icon  
        +b'\x98\x8d\xb2\x17\x01'  # 4 sabs on icon  
        +b'\x29\x0a\xbc\xcf\x01'  # 2 sdtc disabled icon  
        +b'\xcc\xba\xe7\x88\x01'  # 1 "trip" (vs odo)  
        +b'\xe5\xe9\x99\x0c\x01'  # 8 imperial set, metric clear
        +b'\x61\xe9\x41\x18\x01'  # 4 TCS disabled icon  
        +b'\x8a\xa8\xb5\x16\x01'  # 2 vehicle is parked  
        +b'\xb3\xd7\xef\x70\x01'  # 1 RBS active
  
        +b'\x03\x26\x1a\x75\x01'  # 8 "caution brake now" impact warning  
        +b'\x39\xb0\xbf\x06\x01'  # 4 anti bumping on  
        +b'\x3b\x26\xe8\x20\x01'  # 2 downhill assist on  
        +b'\x55\x25\x1a\x7f\x01'  # 1 uphill pushing on  
        +b'\x2b\x71\x39\xf7\x01'  # 8 "H"illpark mode enable  
        +b'\x6b\x64\x4e\xac\x01'  # ?
        +b'\x19\xbd\x86\x00\x01'  # 2 cruise control on  
        +b'\x1a\x93\x7d\x0c\x01'  # 1 external battery installed  
        +b'\x??\x??')  
  
  
This yields a response like  
        16:23 fe=01 00 00 1b 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 66 00 00 00 c8 06 00 00 53 53 53 00 04 00 fa 00  
  
  
more investigation is needed.  

```
vcu 1.2.0
5a a5 bb 23 16 02 fd 01 0a 89 52 76 7e 10 89 7a aa dd 10 c5 0a 44 ac 10 b3 d1 dd a3 10 b2 d1 dd a3 10 ad d1 dd a3 10 ac d1 dd a3 10 af d1 dd a3 10 44 6c e5 6f 10 ae 48 4a ad 10 9e f9 96 90 10 e4 65 9b 9c 10 92 00 9a 22 10 64 d0 f6 a4 08 12 45 6a 61 08 70 e0 e2 b3 08 8a 38 99 e7 08 da b2 89 86 04 a1 24 01 7e 04 4b cb f9 f8 04 75 1d bc a2 04 9f 6f 41 42 01 98 8d b2 17 01 29 0a bc cf 01 cc ba e7 88 01 e5 e9 99 0c 01 61 e9 41 18 01 8a a8 b5 16 01 b3 d7 ef 70 01 03 26 1a 75 01 39 b0 bf 06 01 3b 26 e8 20 01 55 25 1a 7f 01 2b 71 39 f7 01 6b 64 4e ac 01 19 bd 86 00 01 1a 93 7d 0c 01 37 af  

vcu 1.2.2
5a a5 c0 23 16 02 fd 01 0a 89 52 76 7e 10 89 7a aa dd 10 c5 0a 44 ac 10 b3 d1 dd a3 10 b2 d1 dd a3 10 ad d1 dd a3 10 ac d1 dd a3 10 af d1 dd a3 10 44 6c e5 6f 10 ae 48 4a ad 10 9e f9 96 90 10 e4 65 9b 9c 10 92 00 9a 22 10 64 d0 f6 a4 08 12 45 6a 61 08 70 e0 e2 b3 08 8a 38 99 e7 08 da b2 89 86 04 a1 24 01 7e 04 4b cb f9 f8 04 75 1d bc a2 04 8f 12 db 46 04 9f 6f 41 42 01 98 8d b2 17 01 29 0a bc cf 01 cc ba e7 88 01 e5 e9 99 0c 01 61 e9 41 18 01 8a a8 b5 16 01 b3 d7 ef 70 01 03 26 1a 75 01 39 b0 bf 06 01 3b 26 e8 20 01 55 25 1a 7f 01 2b 71 39 f7 01 6b 64 4e ac 01 19 bd 86 00 01 1a 93 7d 0c 01 6c ad
```
  
## patterns  
some status isn't "clearly" communicated, it's a sequence of this that that this, other that that this... here's some examples.  
  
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
  
  
*************

  