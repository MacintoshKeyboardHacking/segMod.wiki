Only accessible while the scooter is on  
./sendcmd.py 5aa5023e16790001002fff  
  
  "cmd 05 04 70 00 "

ecu02
80: 01=left brake
    01=right brake
81: throttle ammt > fa0
82:  20 00 = 2wd
	40 00 = boost


83: 
00=walk
01=park
02=ready eco
03=ready sport
04=ready race


85:  current?  speed*10 in mph?
speed in kph*10

1wd full walk=3b 00
1wd full eco=04 01
1wd full sport=fe 01
1wd full sport=2b 03



86: 01/02=rbs?  current?  load?  torque?
0x64 at full throttle boosted race mode


26:speed
29, 2f: trip distance?


****************
b5: 29 00  1c 00  13 00 
speed, temp, other temp?
b9: 17 00 (front temp?)

b6 temp, b7 hotter temp, b9 another temp



3e: temp in C*10
40:
41:
48:
49:
