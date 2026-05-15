## HARDWARE  
This project currently targets an ESP32-S3 with PSRAM; I like https://www.waveshare.com/wiki/ESP32-S3-Zero  
  
## INSTALL  
### F3/G3/GT3  
For F3/G3/GT3 scooters, separate the BLE board from the VCU and LCD display.  
![alt](https://github.com/MacintoshKeyboardHacking/segMod/blob/main/images/myBLEv4-two.jpg)
connect +5 and GND to pins 1 and 2 of the 10 pin connector.  
remove fuses F302 and F301, and connect UARTs TX/RX to ESP32 module.  
  
### ZT3  
Because this model does not have a separate BLE board, things are different; WIP- progress in github 'discussions' 

## USAGE  
As released, myBLEv4 will attach to WiFi as a client device and present a basic web interface.  
![alt](https://github.com/MacintoshKeyboardHacking/segMod/blob/main/myBLE4/example/myBLEv4-BMS.png)  
![alt](https://github.com/MacintoshKeyboardHacking/segMod/blob/main/myBLE4/example/myBLEv4-admin.png)  

most interaction is by URLs  
/log - a redirection of console output, useful for boot messages and when enabling sniffer  
/admin - allows to update the firmware and add files to filesystem.  don't forget to upload 'header.html'!  

/scan - read all registers 0x00-0xff on ECUs 0x02, 0x04, 0x07, 0x16.  
/refresh - mark all data as stale, ie: reset value change/access indication  
/clear - clear entire map to 00 

/on - turn scooter on  
/off - turn scooter off  

/tx/3e0701b81000 - adds packet structure and sends supplied hex (in this example, read 0x10 bytes from ECU 0x07 (BMS) starting at register 0xb8)  
/set?sniff - enable sniffer (output over serial or /log)  

