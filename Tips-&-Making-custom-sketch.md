## Making custom sketch
1. You need to set GPIO16 low at the beginning of setup() if you want to use buttons in your sketch. Otherwise anytime you push any button, Hugo will restart.
- pinMode(16, OUTPUT);
- digitalWrite(16, LOW);
2. All available ESP8266 GPIOs are used here. You can theoretically use RX, TX and GPIO0 for your own purpose, keep in mind that using RX and GPIO0 will prevent the device from booting up so you need to boot first before connecting anything to these pins. TX should be safe but it's not recommended. If you really need a GPIO, you can solder GPIO5 (connected to status LED).
3. This is NOT IR remote, but with skilled soldering, you can replace status LED (GPIO5) with side-positioned smd IR LED. The functional range of such IR blaster is questionable but status led is positioned rather conveniently for that.

## Other tips
- Don't leave the battery fully charged. It's discharging so slowly it's close to not discharging at all. LiPo doesn't like to lie fully charged for months. Just discharge it a bit just by running Config Portal one time up until it goes to sleep automatically. You will loose some battery life but the battery will be happy!
- Don't let the battery to discharge till dead. Battery has built-in overdischarge protection so it won't catch on fire but the battery won't thank you for that.