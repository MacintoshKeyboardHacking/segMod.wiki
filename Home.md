## technical information regarding Segway's 2025 lineup: the ZT3, G3 Max, and GT3/GT3 Pro


### protocol
* core Ninebot
> 0x5aa5, explained in the PDF published by scooterhacking.org  
* obfuscation/encryption
> implemented in py9b  

### communications interface
* [[UART]]
> the protocol, on a wire  
* [[BLE Beacons]]
> the protocol, wrapped in Nordic UART service  
> BLE beacons identify scooter model using 'manufacturing data'  
> Packet size limits require  

* app <> internet