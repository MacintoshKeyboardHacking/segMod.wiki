### technical information regarding Segway's 2025 lineup: the ZT3, G3 Max, and GT3/GT3 Pro  
incomplete and possibly inaccurate  

## GT3_VCU_V3 (20250206)  

8-pin connector on headunit to 6-pin julet in stalk  

color|label|label|color  
-|-|-|-  
black|G|X|  
blue|12D|X|  
white|KEY|12C|red  
green|CAN-L|CAN-N|yellow  

the red (12C) wire is switched and turns off when the vehicle is resting.  I wonder, is it sourced by the VCU or the DRV?  
the blue (12D) wire turns off when the vehicle is in deep-sleep.  
  
the white (KEY) wire is interesting, the voltage present changes...
volt|state  
-|-  
3.2|dashboard is on  
72|dashboard is off  
16|vehicle is in deep-sleep  
  
flash chip PY25064HA is directly connected to MCU  

## D1X_Core_Mainboard (MVT2)  
  
label|number|number|label  
-|-|-|-  
TX0|10|9|RX0  
RX1|8|7|ID_0  
TX1|6|5|ID_1  
GND|4|3|1WIRE  
5VO|2|1|GND  


## BLE  





### protocol
* core Ninebot
> 0x5aa5, explained in the PDF published by scooterhacking.org  
* obfuscation/encryption
> implemented in py9b  

### communications interface
* [[UART]]
> the protocol, on a wire  
* [[BLE Beacons]]
> the protocol, wrapped in Nordic UART service  
> BLE beacons identify scooter model using 'manufacturing data'  
> Packet size limits require  

* app <> internet