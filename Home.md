## Welcome  
RE documentation on the Segway 'x3 series'  
(2024-2025 F3, G3, GT3, ZT3)  
incomplete and definitely inaccurate  
  
[[Overview]]: I started this project because I felt the existing ninebot scooter hacking scene was unprofessional and disorganized.  Maybe it's a culture thing or language barrier, most of the original R&D seems to have been conducted by non-native english speakers outside the US.  Information and tools are available, but mostly closed-source and with little documentation; in numerous cases vehicle firmware is permanently altered without notification.  Additionally, an eco-system of 'paid' firmware hacks attempts to profit from this situation.  
  
[[Architecture]]: 4 ECUs connected via UART and CANbus  
  


### protocol
* core Ninebot
> 0x5aa5, explained in the PDF published at scooterhacking.org  
> ECUs 0x02 MCU, 0x07 BMS, 0x16 VCU, 0x04 0x23 BLE  
* obfuscation/encryption is used OTA  
> implemented in py9b  

### communications interface
* [[BLE Beacons]]
> the protocol, wrapped in Nordic UART service  
> BLE beacons identify scooter model using 'manufacturing data' and possibly 16bit service ID 0xfe?? or 128bit Nordic UART service ID 
> BLE Packet size limits require fragmentation of UART datastream
* [[BT Classic]]
> advertises as a display, HID, pairs to phone  
> used by auto-unlock  
* app <> internet  
> cloud-hosted by Biadou  