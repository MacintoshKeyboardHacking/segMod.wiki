### technical information regarding Segway's 2025 lineup: the ZT3, G3 Max, and GT3/GT3 Pro

GT3_VCU_V3
20250206


dashboard

bk G		X
bl 12D		X
wh KEY		12C		red
gr CANL		CANN		ylw

-------------

PY25064HA
******************8
BLE
D1X_Core_Mainboard
MVT2

TX0	(9) RX0
RX1	(7) ID_0
TX1	(5) ID_1
GND	(3) 1WIRE
(2) 5VO	(1) GND 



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