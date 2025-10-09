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

0x|reported
-|-
23|KickScooter Air
2c|KickScooter F


***

## Scannable, Advertised Services

### UART Characteristics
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
