# THEN:
## ManufacturerData
### arduino.BLE
    char MANUFDAT[8]={ 0x4E, 0x42, 0x24, 0x00, 0x00, 0x00, 0x00, 0x00 };
    String manStr(MANUFDAT, 8);
    BLEAdvertisementData oAdvertisementData = BLEAdvertisementData();
    oAdvertisementData.setManufacturerData(manStr);
    pAdvertising->setAdvertisementData(oAdvertisementData);

### models
0x4e,0x42|model|encrypt|unk-a|unk-b|unk-c|sum=FF
-|-|-|-|-|-|-
esx|0x21|0x00|0|0|0|xx|
m365pro|0x22|0x00|0|0|0|xx|
Max|0x24|0x02|0|0|0|xx|


## Scannable, Advertised Services

### UART Characteristics (Nordic)
    #define UART    "6E400001-B5A3-F393-E0A9-E50E24DCCA9E"
    #define UART_RX "6E400002-B5A3-F393-E0A9-E50E24DCCA9E" (WR, WR_NR)
    #define UART_TX "6E400003-B5A3-F393-E0A9-E50E24DCCA9E" (NOTIFY, + 0x2902)

### Xiaomi Characteristics, advertised as "complete list of 16-bit uuids:"
    #define SERVICE2_UUID       "FE95"

### this variable reportedly holds the encryption key
    #define SERVICE2_CHA1       "0014"

# NOW
  

### in addition to "UART Characteristics" above "complete list of 128-bit uuids:", connecting also adds 
    #define UART    "6E400001-0000-0000-0070-6A6F66637075"
    #define UART_RX "6E400002-0000-0000-0070-6A6F66637075" (WR, WR_NR)
    #define UART_TX "6E400003-0000-0000-0070-6A6F66637075" (NOTIFY, + 0x2902)

### Xiaomi Characteristics is not present

## Manufacturer data is updated, manufacturer ID is changed from 0x4e42 to 0x4e43

0x4e,0x42|model|encrypt?|unk-a|unk-b|unk-c|sum=FF

0x4e,0x43:01 01 02 00 00 FB (gt3 pro)


*****************************************************

https://nootnooot.codeberg.page/segway-ninebot-ble/devices/
lists current "HW IDs" (in decimal)
  
  
0x01 0x06  
0x09 1EFBA2222R2006  
0xFF 0x4E43 0103 020000 F9  
0x07 0x9ECADC240EE5A9E093F3A3B50100406E  
  
  
0x1801	Generic Attribute  
0x1804	Tx Power  
87290102-3c51-43b1-a1a9-11b9dc38478b	Acessory Information Service  
0xfd44	Find My Network Service  
  
6e400001-b5a3-f393-e0a9-e50e24dcca9e	Nordic UART Service  
 6e400002-b5a3-f393-e0a9-e50e24dcca9e	 RX: Write, Write-NR  
 6e400003-b5a3-f393-e0a9-e50e24dcca9e	 TX: Notify  
  0x2902	CCC  
  
6e400001-0000-0000-006e-696e65626f74	Unknown Service  
 6e400002-0000-0000-006e-696e65626f74	?: Write, Write-NR  
 6e400003-0000-0000-006e-696e65626f74	?: Write, Write-NR  
 6e400004-0000-0000-006e-696e65626f74	?: Notify  
  0x2902	CCC  
 6e400005-0000-0000-006e-696e65626f74	?: Write, Write-NR  
 6e400006-0000-0000-006e-696e65626f74	?: Notify  
  0x2902	CCC  
  
6e400001-0000-0000-0070-6a6f66637075	Unknown Service  
 6e400002-0000-0000-0070-6a6f66637075	 ?: Write, Write-NR  
 6e400003-0000-0000-0070-6a6f66637075	 ?: Notify  
  0x2902	CCC  
  
61751276-fdd6-11ed-be56-0242ac120002	Unknown Service  
  
