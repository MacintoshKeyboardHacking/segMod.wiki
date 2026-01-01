Encryption :(  
  
  
  
The UART upload protocol...  
*******************  
5a a5 04 3e 02 07 00 (f8 36 01 00) total length xx xx  
  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 80 3e 02 08 00 ...  
  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 80 3e 02 08 01 ...  
  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 04 3e 02 09 00 af 1a 65 ff 85 fd  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 02 3e 02 0a 00 00 00 b3 ff  
  
*********************  
5a a5 04 3e 07 07 00 (00 e3 00 00) total length xx xx  
  
5a a5 00 07 3e 0b 00 af ff  
5a a5 80 3e 07 08 00 ...  
5a a5 01 07 3e 0b 00 02 ac ff  
5a a5 80 3e 07 08 c5 ...  
5a a5 01 07 3e 0b 00 c5 e9 fe  
5a a5 04 3e 07 09 00 a8 e9 8e ff 8f fc  
  
5a a5 00 07 3e 0b 00 af ff  
5a a5 02 3e 07 0a 00 00 00 ae ff  
..  
5a a5 07 3e 07 2b 10 03 82 04 ce d0 3a 67 b0 fc  
5a a5 04 07 3e ab 10 03 82 01 01 74 fe  
  
  
***********************  
5a a5 04 3e 16 07 00 00 eb 00 00 b5 fe  
5a a5 01 16 3e 0b 00 00 9f ff  
  
5a a5 80 3e 16 08 00 ...   
5a a5 01 16 3e 0b 00 00 9f ff  
5a a5 80 3e 16 08 01 ...  
5a a5 01 16 3e 0b 00 01 9e ff  
  
5a a5 04 3e 16 09 00 6c ec 8a ff bd fc  
5a a5 01 16 3e 0b 00 00 9f ff  
5a a5 02 3e 16 0a 00 00 00 9f ff  
  
***************************  
5a a5 04 3e 02 07 00 f8 36 01 00 85 fe  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 80 3e 02 08 00 ...  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 80 3e 02 08 01 ...  
5a a5 00 02 3e 0b 00  
5a a5 04 3e 02 09 00 af 1a 65 ff 85 fd  
5a a5 00 02 3e 0b 00 b4 ff  
5a a5 02 3e 02 0a 00 00 00 b3 ff  
  