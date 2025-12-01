## Welcome  
RE documentation on the Segway 'x3 series'  
(2024-2025 F3, G3, GT3, ZT3)  
incomplete and definitely inaccurate  
  
[[Overview]]: I started this project because I felt the existing ninebot scooter hacking scene was unprofessional and disorganized.  Maybe it's a culture thing or language barrier, most of the original R&D seems to have been conducted by non-native english speakers outside the US.  Information and tools are available, but mostly closed-source and with little documentation; in numerous cases vehicle firmware is permanently altered without notification.  Additionally, an eco-system of 'paid' firmware hacks attempts to profit from this situation.  
  
[[Architecture]]: 4 ECUs connected via UART and CANbus  
  
## GT3 Pro Hardware  
  
### control cable  
6-pin julet in stalk to 8-pin connector on dash  
  
### connector on VCU
color|label|label|color  
-|-|-|-  
black|G|X|  
blue|12D|X|  
white|KEY|12C|red  
green|CAN-L|CAN-H|yellow  

(if using an "extension cable" or "header", the colors will be different)  
  
red (12C) wire is switched and turns off when the vehicle is resting.  
blue (12D) wire provides power to the VCU, stays on while resting, turns off when the vehicle is in deep-sleep.  
  
white (KEY) wire is pulled to ground by the power button, pulled to full battery voltage (~80 volts) via 100k when vehicle is off.  
volt|state  
-|-  
3.2|dashboard is on  
76|dashboard is off  
16|vehicle is in deep-sleep  
  
(this "deep-sleep" reading might have just been capacitor? needs retest)  
  
## GT3_VCU_V3 (20250206)  
the flash chip, PY25064HA, is directly connected to the AT32 series MCU, and  
can be read by pulling the RESET pad to GND, needed to tri-state the SPI CLK  
  
test pads for 3.3v, reset, swd, swck are labeled  
  
## D1X_Core_Mainboard (MVT2)  
BLE module present on GT3 Pro, looks the same on Max G3  
  
label|number|number|label  
-|-|-|-  
TX0 1.8v|10|9|RX0 1.8v  
RX1 3.3v|8|7|ID_0 idle 3.3v, pulled to 0 by power button  
TX1 3.3v|6|5|ID_1 idle 3.3v
GND|4|3|1WIRE idle 3.3v, pulsed to 0 by ??  
5VO|2|1|GND  
  
1wire interface should be probed further, might be an easier way to take control  
  
## BT-100 module  
[[BLE]]  
Segway's FCCID is here  
  
48 pins, shielded in GT3 Pro, open in ZX3 seen on ali (20241107 ZT3_VCU_PVT V3)  
MCU appears to be BES2600IUC https://www.bestechnic.com/en/article/83/75.html  
  
https://fcc.report/FCC-ID/2BD7T-IF0001  
https://device.report/ninebot-changzhou-tech/nb-bt100  
  
previous generation BLE MCU was Goodix GR5515IGND, supported by https://github.com/goodix-ble/GR551x.SDK  
  
### protocol
* core Ninebot
> 0x5aa5, explained in the PDF published at scooterhacking.org  
> ECUs 0x07 ?, 0x16 VCU, 0x04 0x23 BLE
* obfuscation/encryption
> implemented in py9b  

### communications interface
* [[BLE Beacons]]
> the protocol, wrapped in Nordic UART service  
> BLE beacons identify scooter model using 'manufacturing data' and possibly 16bit service ID 0xfe?? or 128bit Nordic UART service ID 
> BLE Packet size limits require fragmentation of UART datastream
* [[BT Classic]]
> advertises as a display, HID, pairs to phone  
> used by auto-unlock  
* app <> internet  
> cloud-hosted by Biadou  