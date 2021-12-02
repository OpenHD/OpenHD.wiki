
### GROUND PI

* Raspberry Pi 3b+ Or Pi 4b (recommended)
* Raspberry Pi 3b (Will work but does not have internal dual band hotspot which will reduce functionality).

**Note:** it is not a good idea to use a Pi Zero or a Pi 3A+ on the ground side, you may get it to work but the resource requirements (particularly GPU memory) on the ground are higher than they are on the air side.

### AIR PI

* Raspberry Pi 3a+, 3a, 3b+, 4b (any are recommended, 3a+ is the best combination of small size and performance)
* Raspberry Pi zero 2W will work using custom file available for download over the telegram group.Future versions will natively support Pi Zero 2W
* Raspberry Pi Zero / Zero W (they're mostly the same for this purpose) will work fine but in some cases (Atheros WiFi cards) the CPU is being loaded heavily. You are strongly encouraged to use rtl8812au cards with your Pi Zero. The higher CPU use on the Pi Zero may affect the OpenHD RC system as well, test very carefully before putting anything in the air.
* Raspberry Pi 2B+ is supported but not recommended, the 3b+ and 4b are superior in every way  
* Raspberry Pi Compute Module CM3+ (requires a dt-blob.bin file for your carrier board at the moment, ask for help in Telegram)