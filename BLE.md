## BLE  
### D1X_Core_Mainboard (MVT2)  
connector: present on GT3 Pro, the same connector appears on G3 Max but usage unverified...  
  
label|number|number|label  
-|-|-|-  
TX0 1.8v|10|9|RX0 1.8v  
RX1 3.3v|8|7|ID_0 idle 3.3v, pulled to 0 by power button  
TX1 3.3v|6|5|ID_1 idle 3.3v
GND|4|3|1WIRE idle 3.3v, pulsed to 0 by ??  
5VO|2|1|GND  
  
  
### BT-100  
48 pins, it lives on a carrier board with a LCD and is connected via a 10-pin header (laptop IDE pitch) to the VCU, either G3F3_VCU_PVT_V1 (20241119) in Max G3 GT3_VCU_V3 (20250206) in GT3 PRo.  shielded in GT3 Pro, seen open on ZT3 (20241107 ZT3_VCU_PVT V3)  
Segway's FCCID for the NB-BT100 module used in numerous "3 series" scooters is 2BD7T-IF0001  
  
  
The FCCID site hosts a "usermanual", which describes pinout  
https://fcc.report/FCC-ID/2BD7T-IF0001  
  
the MCU appears to be BES2600IUC https://www.bestechnic.com/en/article/83/75.html  
  
### older models  
previous generation BLE MCU was Goodix GR5515IGND, supported by https://github.com/goodix-ble/GR551x.SDK  
FCCID 2ALS8-KS0004  
  