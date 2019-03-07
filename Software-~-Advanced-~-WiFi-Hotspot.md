## Using the Wifi-Hotspot Functionality

_ Default `WIFI_HOTSPOT=auto` will automatically select best band and frequency depending on capability
- Set `WIFI_HOTSPOT=Y`in openhd-settings-1.txt to manually configure band and frequency of the Wifi hotspot
- Leave `WIFI_HOTSPOT_NIC=internal` if you want to use the internal onboard Wifi adapter of the Pi3 or set it to the MAC address (all lower case, no spaces, dashes or colons) of the wifi adapter you want to use for the Hotspot.
- Configure SSID, and password  in apconfig.txt if desired. Default SSID is "Open.HD", default password is "wifiopenhd", channel is 1.
- Connect to the Wifi hotspot, if you also have a HDMI monitor connected, you should see a message that the device has been detected.

Note: To not interfere with each other, there must be about 130Mhz of "space" between Hotspot frequency and wifibroadcast video transmission frequency. The internal Pi3b wifi card only supports frequencies from 2412MHz to 2472Mhz, so if using the internal wifi card the possibility of interference exists. The Pi3b+ is the best card for hotspot use as the internal WiFi supports both 2.4g and 5.8g.

Other external cards have not been tested much, but Ralink based sticks seem to work for 5Ghz so far.

Please also note, that "normal" Wifi transmission is by far not as stable as wifibroadcast transmission, so be aware that there might be stuttering or badblocks, disconnects or other typical wifi issues when using the Wifi Hotspot. If you need a reliable video stream on the android device, consider using the Ethernet Hotspot or USB Tethering.