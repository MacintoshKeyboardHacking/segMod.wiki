## BLE  

### D1X_Core_Mainboard (MVT2)  
on GT3/Pro: GT3_VCU_V3
on G3/F3: G3F3_VCU_PVT_V1

connector:    
label|number|number|label  
-|-|-|-  
TX0 1.8v|10|9|RX0 1.8v  
RX1 3.3v|8|7|ID_0 idle 3.3v, pulled to 0 by power button  
TX1 3.3v|6|5|ID_1 idle 3.3v
GND|4|3|1WIRE idle 3.3v, pulsed to 0 by ??  
5VO|2|1|GND  
  
  
### NB-BT100  
a low-power BT/BLE 5.3 dual-mode Bluetooth module, equipped
with a Bluetooth SOC containing 4MB Flash and 512KB SRAM; the dual-core M33 processor operates up to 192MHz.

48 pins, it lives on a carrier board with a LCD and is connected via a 10-pin header (laptop IDE pitch) to the VCU, either 'G3F3_VCU_PVT_V1' (20241119) in the Max G3 or 'GT3_VCU_V3' (20250206) in the GT3.  The ZT3 features the same SOC integrated to the VCU board.  AliExpress ZT3 dashboards labeled 'ZT3_VCU_PVT V3' (20241107) have the BT100 unshielded.  
  
Display appears to use st7735 driver  
  
"All GPIO levels only support 1.8 V, please pay attention to the voltage level matching"  
  
Segway's FCCID for the NB-BT100 module used in numerous x3 series scooters is 2BD7T-IF0001  
  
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
  

  
## Registers
16:04 51=2-0-		status=booting, locked    
16:23 25=2-0-		dashboard: booting  
  
16:23 25=1-0-		dashboard: booted, unlocked    
16:23 3d=0-0-1f-d-6-12-	current time  
16:04 51=1-0-		status=booted, unlocked  
  
16:23 25=0-0-		dashboard: shutdown  
16:04 51=0-0-		status=shutdown  
  
16:23 60=0-0-		off  
16:23 60=1-0-		left turn  
16:23 60=2-0-		right turn  
  
16:23 d5=4-0-		
16:23 d5=1-0-		throttle when autopark!  
  
16:23 d5=0-0-		brake... ready to drive engage!  
16:23 d5=8-0-           push a knob "not allowed"   
16:23 d5=c-0-		cruise?  
  
16:23 25=13-00-         (scheduled charging off?)  
16:23 25=11-4-		display pattern unlock thing  

  