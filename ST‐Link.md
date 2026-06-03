




Segway locks the SWD interface during powerup, so you may need to connect the AT32's reset pin 7 (NRST) to ground in order to connect.  You can either manually ground it while flashing or connect to the ST-Link SRST pin for automatic control.  GT3 has a labeled TP, for ZT3 and F3/G3 take it from a nearby capacitor.  
  
If your ST-Link looks like a USB flash drive, it's a fake.  That should be fine, though you should probably update/reinstall an official ST-Link firmware if newly purchassed.  Double-check your connections, there are at least two different pinouts in use!  

Many of the fake ST-Link V2's have the reset pin routed wrong for STM32 programming, connecting to pin 42 (PB6, shown open on schematics from ST) where real STs route to pin 18 (PB0, labeled "T_NRST" in schematic).  This may be correct for STM8 use; adding a 100ohm resistor from pin 18 to the RST terminal will correct operation with STM32 - https://chauquest.com/index.php/article/why-your-st-link-v2-reset-doesnt-work-and-how-to-fix-it/  
  
