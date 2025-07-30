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

0x|reported
-|-
23|KickScooter Air
2c|KickScooter F


***

## Scannable, Advertised Services

### UART Characteristics
    #define UART    "6E400001-B5A3-F393-E0A9-E50E24DCCA9E"
    #define UART_RX "6E400002-B5A3-F393-E0A9-E50E24DCCA9E"
    #define UART_TX "6E400003-B5A3-F393-E0A9-E50E24DCCA9E"

### Xiaomi Characteristics
    #define SERVICE2_UUID       "FE95"
    #define SERVICE2_CHA1       "0014"
