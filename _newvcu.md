## Segway x3 VCU (formerly DRV (formerly ESC))

### Registers
Index | Size | Access | Function
----- | ---- | ------ | --------
 00 | u16 | Ro | Magic 0x505C
 10 | 14*u8 | Ro | Vehicle SN
 17|||read 
 18|||read 
 19|||read 
|||
 1C | u16 | RW | vcu state, polled by BLE 0x04
 1D | u16 | RW | config flags
 1E | u16 | RW | config flags
 1F | u16 | RW | config flags
|||
 2E | u16 | RW | BLE wr/ack this
|||
 42 | u8 | RW | start speed, km/h
 46|||read by SHU on connect
 47 | u8 | RW | L: eco speed, km/h
 48 | 2*u8 | RW | H: sport speed, km/h  L: race speed, km/h
 49 | u16 | RW | auto-poweroff after, minutes
 4A | u16 | RW | ??
 4B | u16 | RW | ??
 4C | u16 | RW | ??
 4D | u16 | Ro | ??
 4E | u16 | Ro | ??
 4F | u16 | RW | ??
 55 | u16 | Ro | battery, %
 56 | u16 | Ro |
 57 | u16 | Ro | throttle? (0-1b4)
 5A | u16 | Ro | drive mode (01=walk, 02=eco, 03=sport, 04=race)
 5B | u16 | RW | ??
 5C | u16 | RW | ??
 5D | u16 | RW | brake light (0=brighter, 1=flashing)
 61 | 4*u4 | RW | digital lock code
 62 | u16 | Ro | ride timer that stops sometimes (when parked?)
 63 | u16 | Ro | ride timer that doesn't stop
 65 | u16 | RW | ??
 66 | u16 | RW | ??
 68 | u16 | Ro | ride timer starts 0
 69 | u16 | Ro | faster ride timer starts 0
 6A | u16 | Ro | mid speed timer starts 0
 68 | u16 | Ro | 04/0e/18 01?
|||
 6E | u16 | RW | ??
 6F | u16 | RW | ??
 70 | u16 | RW | energy recovery (0=disable, 1=weak, 2=standard)
 71 | 8*u4 | RW | pattern code lock, symbols
 72 | u16 | RW | ??
 73 | u16 | Ro | ??
 74 | u16 | RW | alarm sensitivity (0=low, 1=standard, 2=high)
|||
 D2 | u16 | Ro | Dashboard (0x23) writes ambient light level here
 EO | u16 | RW | ??
 E1 | u16 | RW | ??
 E9 | u16 | RW | ??
  
??: RW, locations identified as R/W by 'mbt-writescan'  

*********************

## Segway x3 BLE (formerly part of VCU (once referenced to as MCU))

### Registers
Index | Size | Access | Function
----- | ---- | ------ | --------
 03 | | RW | ??
 04 | | RW | ??
 06 | | RW | ??
 07 | | RW | ??
 08 | | RW | ??
 09 | | RW | ??
 0a | | RW | ??
 0b | | RW | ??
 0c | | RW | ??
 0e | | RW | ??
 0f | | RW | ??
 10 | | RW | ??
 11 | | RW | ??
 12 | | RW | ??
 13 | | RW | ??
 14 | | RW | ??
 16 | | RW | ??
 17 | | RW | ??
 18 | | RW | ??
 19 | | RW | ??
 1a | | RW | ??
 1b | | RW | ??
 1c | | RW | ??
 1d | | RW | ??
 20 | | RW | ??
 25 | | RW | ??
 26 | | RW | ??
 2a | | RW | ??
 36 | | RW | ??
 3a | | RW | ??
 3b | | RW | ??
 3c | | RW | ??
 40 | | RW | ??
 50 | | RW | ??
 a4 | | RW | ??
 a5 | | RW | ??
 00 | | RW | ??
 03 | | RW | ??
 04 | | RW | ??
 06 | | RW | ??
 07 | | RW | ??
 08 | | RW | ??
 09 | | RW | ??
 0a | | RW | ??
 0b | | RW | ??
 0c | | RW | ??
 0e | | RW | ??
 0f | | RW | ??
 10 | | RW | ??
 11 | | RW | ??
 12 | | RW | ??
 13 | | RW | ??
 14 | | RW | ??
 16 | | RW | ??
 17 | | RW | ??
 18 | | RW | ??
 19 | | RW | ??
 1a | | RW | ??
 1b | | RW | ??
 1c | | RW | ??
 1d | | RW | ??
 20 | | RW | ??
 25 | | RW | ??
 26 | | RW | ??
 2a | | RW | ??
 36 | | RW | ??
 3a | | RW | ??
 3b | | RW | ??
 3c | | RW | ??
 40 | | RW | ??
 50 | | RW | ??
 a4 | | RW | ??
 a5 | | RW | ??

      8 5a a5 02 16 23 03 25 01 00 9b ff - display page, selected

     44 5a a5 02  16 23 03  60 00 00 61 ff
     42 5a a5 02  16 23 03  60 02 00 5f ff
     92 5a a5 02  16 23 03  62 00 00 5f ff
     20 5a a5 02  16 23 03  64 1c 00 41 ff
     54 5a a5 02  16 23 03  64 1d 00 40 ff
     13 5a a5 02  16 23 03  d5 00 00 ec fe

      6 5a a5 04 16 23 03 d3 42 84 00 00 26 fe - related to screen display during pattern unlock

      2 5a a5 06 16 23 03 3d 00 00 12 13 27 36 fe fe - time




