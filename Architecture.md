Early model Segway scooters used 3 STM32/STM8 MCUs connected by 1-wire or 2-wire UARTs running the Ninebot protocol.  
since before "x3 series", VCU and DRV modules moved to AT32, a compatible MCU.  https://github.com/etransport/ninebot-docs/wiki/ES2ESC  
  
the names have changed; MCU now refers to the Motor Control Unit, previously this was referred to as an ESC like in RC cars, or occaionally the DRV.  "x3 series" scooters use a CANbus link between the MCU and the VCU, where the analog brake and throttle sensors connect; the BLE is used to run bluetooth and the LCD display, connected to the VCU via 2-wire 3.3v UART.  
  
In addition to CAN-H and CAN-L, the control cable contains wires for GND and two switched 12V; 1 powers the VCU, another the lighting.  The last wire, labeled KEY, acts as the power button when shorted to ground; Be careful, this line carries the full battery voltage (80v on GT3 Pro) when idle.  
  
The BLE module is responsible for the scooter display and Bluetooth functions, but operation is generally controlled by the VCU.  If removed, the GT3 operates normally (but beeps constantly).  Connection to GT3 and G3 Max is a two row 10-pin 2.0mm header.  Two UARTs are exposed, a 3.3v TX/RX pair running Ninebot protocol and a 1.8v pair which outputs BLE sourced debug information (firmware 0.4.0+?).  
Two "ID" pins are present, 1 is 3.3V pulled to 0 by power button, 1 seems always 3.3V.  A 1-wire pin was not seen to produce any output.  