Currently, the BLE update file is delivered unencrypted but VCU,MCU,BMS are encrypted with unique (?) keys before download and passed through to their destination unchanged.  
  

The UART upload protocol...  
```
5a a5   04   3e 02   07 00 [f8 36 01 00]=length xx xx  
5a a5   00   02 3e   0b 00 xx xx  
  
5a a5   80   3e 02   08 00 [0x80 bytes] xx xx  
5a a5   00   02 3e   0b 00 xx xx    
5a a5   80   3e 02   08 01 xx xx  
5a a5   00   02 3e   0b 00 xx xx  
...
5a a5   04   3e 02   09 00 [af 1a 65 ff]=sum^ffff xx xx  
5a a5   00   02 3e   0b 00 xx xx  

5a a5   02   3e 02   0a 00 00 00 xx xx  
```
```  
5a a5   04   3e 07   07 00 [00 e3 00 00]=length xx xx  
5a a5   00   07 3e   0b 00 xx xx

5a a5   80   3e 07   08 00 [0x80 bytes] xx xx  
5a a5   01   07 3e   0b 00 02 xx xx
...
5a a5   80   3e 07   08 c5 [0x80 bytes] xx xx  
5a a5   01   07 3e   0b 00 c5 xx xx  

5a a5   04   3e 07   09 00 [a8 e9 8e ff]=sum^ffff xx xx  
5a a5   00   07 3e   0b 00 xx xx  

5a a5   02   3e 07   0a 00 00 00 xx xx  
...  
5a a5   07   3e 07   2b 10 03 82 04 ce d0 3a 67 xx xx 
5a a5   04   07 3e   ab 10 03 82 01 01 xx xx  
```  
```
5a a5   04   3e 16   07 00 00 eb 00 00 xx xx  
5a a5   01   16 3e   0b 00 00 xx xx  
  
5a a5   80   3e 16   08 00 [0x80 bytes] xx xx  
5a a5   01   16 3e   0b 00 00 xx xx
5a a5   80   3e 16   08 01 [0x80 bytes] xx xx  
5a a5   01   16 3e   0b 00 01 xx xx  
...
5a a5   04   3e 16   09 00 [6c ec 8a ff]=sum^ffff xx xx  
5a a5   01   16 3e   0b 00 00 xx xx  

5a a5   02   3e 16   0a 00 00 00 xx xx  
```