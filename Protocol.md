## packet forat
0x5a,0xa5|len|src|dst|cmd|idx|data|crc lo,hi
-|-|-|-|-|-|-|-
-|1|3e|20|1|10|1a|?? ??


## commands

cmd|data||
-|-|-
1|addr|read, seen 0x20-0x23
2|write|data to write
3|write no response|data to write