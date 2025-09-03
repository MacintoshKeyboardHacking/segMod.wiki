# pinouts
## control cable, DRV and stalk connector    
6-pin julet  

## control cable, VCU connector  
color|label|label|color  
-|-|-|-  
black|G|X|  
blue|12D|X|  
white|KEY|12C|red  
green|CAN-L|CAN-H|yellow  

if using an 'extension cable' or 'header', the colors will be different.  

red (12C) wire is switched and turns off when the vehicle is resting.  
blue (12D) wire provides power to the VCU which turns off when the vehicle is in deep-sleep, it stays on while resting if 'abnormality alert' is enabled.  
Probably somewhere inside the DRV there are 12B and 12A  
  
the white (KEY) wire is interesting, the voltage present changes...
volt|state  
-|-  
3.2|dashboard is on  
76|dashboard is off  
16|vehicle is in deep-sleep (? doublecheck, maybe just residual capacitor...)  
  
tested pulling to GND via 10k resistor, voltage went from 78 to 7, so there must be a series impedance of 100k.  Short to ground behaves as the power button.  
  
## GT3_VCU_V3 (20250206)  
flash chip PY25064HA is directly connected to the MCU, an AT32 series  
pads for 3.3v reset swd swck are labeled  
