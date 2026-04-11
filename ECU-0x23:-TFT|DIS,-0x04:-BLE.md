## BLE  

### D1X_Core_Mainboard (MVT2)  
on GT3/Pro: GT3_VCU_V3
on G3/F3: G3F3_VCU_PVT_V1

connector:    
label|number|number|label  
-|-|-|-  
TX0 1.8v|10|9|RX0 1.8v  
RX1 3.3v|8|7|IO_0 idle 3.3v, pulled to 0 by power button  
TX1 3.3v|6|5|IO_1 idle 3.3v
GND|4|3|1WIRE idle 3.3v, pulsed to 0 by ??  
5VO|2|1|GND  
  
all the pins connect to the BT100 SoC; there are voltage level shifters on TX1,RX1,IO_0,IO_1, and 1WIRE pins.  TX and RX are connected through fuses, the others through 0 ohm resistors, making access and isolation straightforward.
  
### NB-BT100  
Segway's FCCID for the NB-BT100 module used in numerous x3 series scooters is 2BD7T-IF0001  
"a low-power BT/BLE 5.3 dual-mode Bluetooth module, equipped with a Bluetooth SOC containing 4MB Flash and 512KB SRAM; the dual-core M33 processor operates up to 192MHz."

48 pins, it lives on a carrier board and runs something called NBOS to manage the display appears to use st7735 driver  
  
"All GPIO levels only support 1.8 V, please pay attention to the voltage level matching"  
If you want to connect to the TX0 SoC UART, you should use a 1.8volt interface; however I was able to receive NBOS output using a regular 3.3v CP2102 that I removed the RX input pull-up.
  
  
FCC hosted datasheet  
https://fcc.report/FCC-ID/2BD7TIF0001/7036062.pdf  
  
FCC internal photos  
https://fcc.report/FCC-ID/2BD7T-IF0001/7036060  
  
the MCU appears to be a BES2600IUC https://www.bestechnic.com/en/article/83/75.html  
https://device.report/wifi/WFA120985  
not quite the same chip datasheet: https://www.bestechnic.com/Uploads/keditor/file/20241011/20241011105539_55063.pdf  
  
https://device.report/ninebot-changzhou-tech/nb-bt100  
  

 
### older models  
a previous generation BLE (FCCID 2ALS8-KS0004) used Goodix GR5515IGND MCU, supported by https://github.com/goodix-ble/GR551x.SDK  
  

  
## ECU 0x04 BLE: Registers
0x51: xx 00, 0=off, 1=running, 2=booting   


## ECU 0x23 TFT: Registers
0x25: xx 00, display 0=off, 1=drive, 2=logo, many others...  
  0x11 timer: pattern unlocking  
  0x13 0x00 : scheduled charging off  
  
0x3d: 00 00 DD HH MM SS: DD=day #, current time  

0x60: [. . . . . . . RT LT] 00  dashboard turn indicators  
0xd5: dashboard display info message, 0=none  
+1 autopark enabled  
+4 cruise?  
+8 not allowed  
  
