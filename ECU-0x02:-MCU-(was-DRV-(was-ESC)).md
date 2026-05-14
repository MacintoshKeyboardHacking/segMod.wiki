Only accessible while the scooter is on  
./sendcmd.py 5aa5023e16790001002fff  
  
data from GT3 Pro, now mostly obsolete; refer to https://github.com/MacintoshKeyboardHacking/segMod/blob/main/myBLE4/x3regs.h for up-to-date info


  
  "cmd 05 04 70 00 " seen during a write scan, something different about this addr



*** registers  
     MCU version: 0x19  

  
                                                         throttle?  amps*10?  speed?  
      3 3e<02 20: 00 00  00 00  00 00  00 00  00 00  00 00  bb 00  00 00  
      0x26: = speed in km/h * 10  
  
    413 02 3e 28: 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 (charging)  
      5 3e<02 28: 00 00  46 01  00 00  00 00  00 00  00 00  00 00  45 01  
                         ^^^^^                                     ^^^^^   -   distance?  
  
         trip drive time*100  ^^^^^ trip power time minutes*100  
      2 3e<02 30: 3a 0c  00 00  c9 10  00 00  00 00  00 00  00 00  00 00  
      1 02 3e 30: 00 00  00 00  60 00  00 00 00 00 00 00 00 00 00 00  12%
      1 02 3e 30: 00 00  00 00  2a da  00 00 00 00 00 00 00 00 00 00  85%
  
  
     36 3e<02 38: 00 00  00 00  00 00  00 00  00 00  00 00  e0 01  00 00  
                                                           tempC*10  
      1 3e<02 38: 00 00  00 00  00 00  00 00  00 00  00 00  b4 00  00 00  

     charigng:  
      280 5a a5 10 02 3e 04 38: 00 00 00 00 00 00 00 00 00 00 00 00 f0 00 00 00  
      135 5a a5 10 02 3e 04 38: 00 00 00 00 00 00 00 00 00 00 00 00 e6 00 00 00  
  
		tempC*10 tempC*10?  
      1 3e<02 40: aa 00  aa 00  00 00  20 03  01 00  00 00  00 00  00 00  
      3 3e<02 40: ea 01  d6 01  00 00  20 03  01 00  00 00  00 00  00 00  
      6 3e<02 40: 94 02  62 02  00 00  20 03  01 00  00 00  00 00  00 00  
                  ^^^^^  ^^^^^ speed km/h * 10 ?  
     charging:  
       12 5a a5 10 02 3e 04 40: 04 01 04 01 00 00 20 03 01 00 00 00 00 00 00 00  
      165 5a a5 10 02 3e 04 40: be 00 be 00 00 00 20 03 01 00 00 00 00 00 00 00  
  
  
               tempC*10 tempC*10  
      1 3e<02 48: a0 00  b4 00  00 00  00 00  00 00  00 00  00 00  00 00  
      6 3e<02 48: 9a 01  86 01  00 00  00 00  00 00  00 00  00 00  00 00  
      3 3e<02 48: 86 01  9a 01  00 00  00 00  00 00  00 00  00 00  00 00  
                  ^^^^^  ^^^^^ speed, rpm?
     charging:  
      122 5a a5 10 02 3e 48: f0 00 f0 00 00 00 00 00 00 00 00 00 00 00 00 00 83 fd
      151 5a a5 10 02 3e 48: e6 00 f0 00 00 00 00 00 00 00 00 00 00 00 00 00 8d fd
      147 5a a5 10 02 3e 48: e6 00 e6 00 00 00 00 00 00 00 00 00 00 00 00 00 97 fd




                                                     tempC-20  
      5 3e<02 60: 00 00  00 00  00 00  00 00  00 00  0d 00  00 00  00 00  
      5 3e<02 60: 00 00  00 00  00 00  00 00  00 00  29 00  00 00  00 00  

     charging:    
      101 02 3e  70: 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00  
        1 02 3e  70: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  


  
                 brakes  throtl +20=2wd,+40=turbo  +mode        kph*10? regen?  
      2 3e<02 80: 00 00  6c 07  20 00              03 00  00 00  ea 00  03 00  00 00  
      2 3e<02 80: 01 01  00 00  20 00              04 00  00 00  4f 01  00 00  00 00  
      2 3e<02 80: 00 00  a0 0f  20 00              03 00  00 00  f4 01  2b 00  00 00  

                                              speed limits kmh    volts*10  
      3 3e<02 88: 01 00  01 00  00 00  00 00  33 00  33 00  33 00  ff 02  
 
              watts avg  watts1 watts2 postive_only_watts_avg  ?  ? ? 
      3 3e<02 90: 62 00  cd 00  b9 00  d8 01  00 00  01 00  00 00  00 00  
      5 02 3e 90  03 00  ff ff  ff ff  00 00  00 00  00 00  00 00  00 00 (charging)  
      9 02 3e 90  00 00  01 00  03 00  00 00  00 00  00 00  00 00  00 00  

      1 3e<02 a0: ce 07  01 08  0b 08  f8 07  06 09  e3 08  d0 07  da 07  
      3 3e<02 a0: cd 07  f3 07  11 08  f9 07  61 04  27 07  ce 07  e4 07  

      a0-a3 xx07-xx08
      a4-a5 decrement
      a6-a9 xx07-xx08
      aa-ab decrement

      6 3e<02 a8: 0a 08  eb 07  02 09  e7 08  ba 0d  65 06  00 00  00 00  
      3 3e<02 a8: 0a 08  eb 07  75 05  48 07  64 0d  67 06  00 00  00 00  

                                                            tempC+20  per trip counter
      2 3e<02 b0: 00 00  00 00  00 aa  00 00  00 00  2f 00  10 00  60 00  
      3 3e<02 b0: 00 00  00 00  00 aa  00 00  00 00  55 01  10 00  46 00  
                                                      ^^^ averaged watts?

                        per-trip                   TCS/Boost consumption %
      1 3e<02 b8: 00 00  3e 00  00 00  00 00  00 00  4b 00  00 00  00 00  
      2 3e<02 b8: 00 00  7e 00  00 00  00 00  00 00  07 00  00 00  00 00  

***********************

*** misc  
  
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
  
b5: 29 00  1c 00  13 00 
speed, temp, other temp?  
b9: 17 00 (front temp?)  
  
b6 temp, b7 hotter temp, b9 another temp  
3e: temp in C*10  
