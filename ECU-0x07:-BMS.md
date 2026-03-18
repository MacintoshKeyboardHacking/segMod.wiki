## Hardware  
  
I'm scared to tamper with MY battery, but these SALE-SAMOKAT Russians don't give a fsck: https://www.youtube.com/watch?v=Tett4oTqK74&t=1669s  
  
Looks like "business as usual" with STMicro architecture... with careful measuring it should be possible to drill a hole through the case and hit the STlink pads accurately, avoiding a dangerous and damaging disassembly, but let's hope that doesn't become necessary... I'd rather maintain any and all Segway safety measures.  

I haven't verified the connection between the MCU and BMS yet.  Previous generations used a TX/RX UART pair, but previous generations also used 1-wire UART for the control cable to VCU and with the x3 series that's now CANbus.  
  
  
## Registers

0e: reported BMS version  
10: # of Series  
11: nominal voltage x10  
  
59: charge cycles  
5a: mAh total capacity  
5b: mAH battery remaining  
  
82 = "85%" - set charge point?  
89:  
8a: battery health (ie: remaining cap 29670mAh /10)  
8b = 0, "??? extreme discharge time???"  
8c: voltage *100  
8d: current  
8e: full charge % capcity/health  
8f: current charge (0xCE: alternate, higher charge?)  
  
94 = charge minutes remaining  
95: total output capacity Ah???  
  
96-9d = 8 cell temps  
a0-b3 = 20 cell volts  
  
e1..e4  
f5..f8  

f9: overall temp  





  

        07 00: 00 00  07 00  ?? ??  ?? ??  ?? ??  ?? ??  ?? ??  ?? ??  
        07 08: ?? ??  00 00  7c 32  00 00  04 00  01 00  04 01  00 00  
  
                                         current WH cap    factory WH capacity   
        07 10: 14 00  d0 02  08 00  b8 0b [3f 00  0c 0d]  8e 0d  fc 0d  
        07 10: 14 00  d0 02  08 00  b8 0b  6c 00  0c 0d  8e 0d  fc 0d  
               20     720    8      3000   108    3340   3470   3580
  
               maybe cell voltage/current limit threshold?
        07 18: 42 0e  9c 0e  f6 0e  50 0f  be 0f  f0 0f  54 10  00 00  
               3650   3740   3830   3920   4030   4080   4180

        07 20: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 28: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 30: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 38: 00 00  00 00  1f 00  00 00  00 00  1e 00  00 00  00 00  
        07 40: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 48: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 50: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  e8 03  
                                                                1000  
                            WH fcty WH remain  
        07 58: 00 00  08 00  b8 0b [d0 02] 00 00  00 00  00 00  00 00  WH remaining?  
        07 58: 00 00  08 00  b8 0b  f6 09  00 00  00 00  00 00  00 00  charged to 85%  

        07 60: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 68: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 70: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
        07 78: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  

        07 80: 00 00  00 00  64 00  00 00  00 00  00 00  00 00  00 00  

                             3000         
        07 88: 02 00  00 00  b8 0b  00 00 [cb 1b][8e 01] 64 00 [18 00] (volts*100) (charge current) (100) (current charge %)  
        07 88: 02 00  00 00  b8 0b  00 00  dc 1f  00 00  64 00  55 00  charged to 85%  
        07 88: 02 00  00 00  b8 0b  00 00  e3 1f  fb ff  63 00  55 00

  
       80, norm volt? available amps*100?  est charge time?
        07 90:*20 03*[50 19] 04 00 *00 00*[06 01] f0 0c  1b 00  1a 00  .... 2 bi-cell temp  
        07 90: 20 03  64 19 [01 00] 00 00  00 00  73 09  17 00  16 00  unplugged, really idle  
                         discharge/regen/?  

        07 98: 1b 00  1a 00  1b 00  1b 00  1c 00  1b 00 *00 00**00 00* 6 bi-cell temp  
  
        07 a0: e9 0d  ea 0d  ea 0d  ea 0d  e8 0d  e8 0d  e9 0d  e8 0d  16 per-cell voltage  
        07 a8: e8 0d  e8 0d  e4 0d  e6 0d  e5 0d  e6 0d  e4 0d  e8 0d  "  
        07 b0: e8 0d  e7 0d  e7 0d  e3 0d  00 00  00 00  00 00  00 00  "
  
        07 b8: 00 00  00 00  00 00  00 00  00 00  00 00  00 00  00 00  
  
              03=charging                         20498  21570  13143
        07 c0:[03 00] 00 00  00 00  45 00  0e 00  12 50  42 54  57 33  drive mode?  
        07 c0: 01 00  00 00  00 00  45 00  0e 00  12 50  42 54  57 33  
  
        07 c8: 33 20  58 02  e1 00  20 01  00 00  04 00 [18 00] 00 00   percent charged
        07 c8: 33 20  58 02  81 00  20 01  00 00  04 00  55 00  00 00  
  
                             2160
        07 d0: 00 00 [7b 00] 70 08  00 00 [05 00] 00 00  00 00  00 00  
        07 d0: 00 00  33 06  70 08  00 00  49 00  00 00  00 00  00 00  something remaining?  
                    KWH_added KWH_fctycap
  
                      972
        07 d8: 00 00 [cc 03] 00 00  00 00  00 00  00 00  00 00 [95 17] 
        07 d8: 00 00  cf 03  00 00  00 00  00 00  00 00  00 00  02 69  
  
                   lifetime energy out         8685
        07 e0: 00 00 [3a d7 01 00] [ed 21] 00 00  00 00  00 00  00 00  total distance?  
        07 e0: 00 00  d0 dc  01 00  54 22  00 00  00 00  00 00  00 00  
  
                                                  13152
        07 e8: 00 00  00 00  20 00  00 00  0a 7f [60 33] 00 00  00 00  
        07 e8: 00 00  00 00  20 00  00 00  0a 7f  61 34  00 00  00 00  

  
               1000          679    777
        07 f0: e8 03  00 00 [a7 02][09 03] 00 00  00 00  00 00  00 00  
        07 f0: e8 03  00 00  8f 09  20 0a  00 00  00 00  00 00  00 00  
   6 3e<07 f0: e8 03  00 00  00 05  e6 04  00 00  00 00  00 00  00 00  

  
## commands  
not much so far, just reads and writes and FW updates.  
  
5a a5 04 3e 07 07 00 00 e3 00 00 cc fe  
5a a5 00 07 3e 0b 00 af ff  

