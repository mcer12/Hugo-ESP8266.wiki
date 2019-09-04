You can flash your own Arduino sketch or pick one in this project's Firmwares directory. This guide assumes you have experience with flashing esp8266 and Arduino IDE.

## A) USB
1. Connect the device to your PC via microUSB connector  
2. Choose appropriate COM port in arduino IDE and select correct settings as shown in image below (pay attention to Flash size and reset method settings).  
3. Upload the sketch. The integrated CH340 chip should handle up to 921600 baud but if you're having issues, lower the baud rate to 115200  
NOTE: If the device doesnt show up in available ports, you probably don't have CH340 driver installed
alt text    
  
![alt text](https://raw.githubusercontent.com/mcer12/Hugo-ESP8266/master/Images/ide_settings.png)

## B) Arduino OTA
NOTE: For OTA, you need to first set your wifi credentials in Hugo's config portal.

1. If you have Arduino IDE open, close it.  
2. Push buttons 1 and 3 at the same time and hold them until the led starts blinking fast and release. OTA will now be available for 5 minutes.  
3. Open arduino IDE and in available ports list there should be your remote.
4. Upload your sketch as usual  

## C) SERIAL BREAKOUT
Once you open up the enclosure, you will find the usual breakout pins for ESP8266: VCC, GND, RX, TX, GPIO0. You can solder a header to them but it won't fit in the enclosure anymore so I advise to solder the wires directly if you decide to go with this option.
IMPORTANT: Do NOT connect VCC to external power source!