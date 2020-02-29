## Using the Wifi-Hotspot Functionality

Default `WIFI_HOTSPOT=auto` will automatically select best band and frequency depending on capability

- Set `WIFI_HOTSPOT=Y`in openhd-settings-1.txt to manually configure band and frequency of the Wifi hotspot

- Configure SSID, and password in apconfig.txt if desired. 

- Default SSID is `Open.HD`, default password is `wifiopenhd`

- If your ground station has an HDMI monitor or 7" touchscreen connected, once you connect to the hotspot you should see a message that a device has connected to the hotspot

Note: There must be about 130Mhz of "space" between the wifi hotspot frequency and the wifibroadcast video transmission frequency. 

The Raspberry Pi 3B built-in wifi only supports frequencies from 2412MHz to 2472Mhz, so if using 2.4Ghz cards for the air<->ground connection, the possibility of interference exists. 

The Raspberry Pi 3B+ is the best model if you want to use the wifi hotspot, as the built-in wifi supports both 2.4Ghz and 5.8Ghz bands.

Please also note, that "normal" wifi connections are not as stable as wifibroadcast transmission, so be aware that there might be stuttering, packet loss, disconnects, or other typical wifi issues. 

If you need a reliable video stream while using the hotspot, consider using the ethernet hotspot or USB tethering.