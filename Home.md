### Segway "3" series  
2024-2025 G3 Max, ZT3, GT3  
incomplete and definitely inaccurate  

## control cable  
6-pin julet in stalk to 8-pin connector on dash  

### connector on VCU
color|label|label|color  
-|-|-|-  
black|G|X|  
blue|12D|X|  
white|KEY|12C|red  
green|CAN-L|CAN-H|yellow  

if using an 'extension cable' or 'header', the colors will be different.  

red (12C) wire is switched and turns off when the vehicle is resting.  I wonder, is it sourced by the VCU or the DRV?  
blue (12D) wire provides power to the VCU, turns off when the vehicle is in deep-sleep.  stays on while resting if 'abnormality alert' is enabled.  
  
white (KEY) wire is interesting, the voltage present changes...
volt|state  
-|-  
3.2|dashboard is on  
76|dashboard is off  
16|vehicle is in deep-sleep  
  
tested pulling to GND via 10k resistor, voltage went from 78 to 7, so there must be a series impedance of 100k?  Short to ground=power button.


  
## GT3_VCU_V3 (20250206)  
flash chip PY25064HA is directly connected to the MCU, an AT32 series  
pads for 3.3v reset swd swck are labeled


## BLE  
### D1X_Core_Mainboard (MVT2)  
present on GT3 Pro  
  
label|number|number|label  
-|-|-|-  
TX0 1.8v|10|9|RX0 1.8v  
RX1 3.3v|8|7|ID_0 idle 3.3v, pulled to 0 by power button  
TX1 3.3v|6|5|ID_1 idle 3.3v
GND|4|3|1WIRE idle 3.3v, pulsed to 0 by ??  
5VO|2|1|GND  
  
  
### BT-100  
Segway's FCCID is here  
  
48 pins, shielded in GT3 Pro, open in ZX3 (20241107 ZT3_VCU_PVT V3)  
MCU appears to be BES2600IUC https://www.bestechnic.com/en/article/83/75.html  
(1+17)	(12)     (18)  
  
previous generation BLE MCU was Goodix GR5515IGND, supported by https://github.com/goodix-ble/GR551x.SDK  



### protocol
* core Ninebot
> 0x5aa5, explained in the PDF published at scooterhacking.org  
> ECUs 0x07 ?, 0x16 VCU, 0x04 0x23 BLE
* obfuscation/encryption
> implemented in py9b  

### communications interface
* [[UART]]
> the protocol, on a wire  
* [[BLE Beacons]]
> the protocol, wrapped in Nordic UART service  
> BLE beacons identify scooter model using 'manufacturing data' and possibly 16bit service ID 0xfe?? or 128bit Nordic UART service ID 
> BLE Packet size limits require fragmentation of UART datastream
* [[BT Classic]]
> advertises as a display, HID, pairs to phone  
> used by auto-unlock  
* app <> internet  
> cloud-hosted by Biadou  