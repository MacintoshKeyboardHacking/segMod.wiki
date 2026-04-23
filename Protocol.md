## bluetooth protocol documentation  
regarding Bluetooth and protocol documentation, I highly recommend https://nootnooot.codeberg.page/segway-ninebot-ble/  
the author's focus appears to be Segway's eMoped products (not available in the US, otherwise I'd buy one!) but the communication protocol is the same.  
  
  
(the following is largely obsolete)
## ninebot protocol packet format
0x5a,0xa5|len|src|dst|cmd|idx|data|crc lo,hi
-|-|-|-|-|-|-|-
-|1|3e|20|1|10|1a|?? ??
  
  
## commands

cmd|function|data|
-|-|-
1|read|# bytes to read
2|write|data to write
3|write no response|data to write
4|read response|read bytes
5|write response|status
  
// this is per sniffing  
if (wr_ack) {  
5a a5 pLEN=2 pDST=0x23 pSRC=0x16 pCMD=5 [1] [0]=write success  
                }  
  
