EZ-WiFiBroadcast as of now supports the follwing Pi models:
* Raspberry Pi 3B, 3B+, 3A+
* Raspberry Pi 2B
* Raspberry Pi A+ 
* Raspberry Pi 1B+  
* Raspberry Pi Zero, Zero W


### Notes 
AirPi: The Pi A+, 1B+, and Zero CPUs are around 75% maxxed out with standard settings (6Mbit bitrate, 8/4/1024 FEC). Two AirPi WiFi dongles and bitrates above about 9Mbit/s (depending on FEC settings etc.) will not be possible.

GroundPi: Raspberry Pi1 and Pi Zero are not supported in the ground role. Use at least a Pi2 or Pi3.- i.e:
* **GroundPi needs to be at least a Pi2** 

* **DO NOT USE Pi3A+ as GroundPi** the smaller amount of ram will cause a crash after some time

* **Pi Zero requires a different camera adapter cable**