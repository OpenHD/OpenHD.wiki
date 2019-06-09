## Configuration profiles

To quickly change settings on the field, 4 different configuration profiles selectable via BCM GPIO pins (do not confuse gpios with header pin numbers) are supported. This way, DIP switches, 3-way switches, or jumpers (as basic as a wire as in the picture below) can be used to change configuration, similar to analog gear. In other words you only have to ground the gpio pins that correspond to the desired configuration profile.

2 BCM GPIOs (number 20 and 21) give 4 possible combinations, from openhd-settings-1.txt to openhd-settings-4.txt. Just make a copy of your existing openhd-settings-1.txt with a new number and make desired changes (e.g. frequency, or camera settings) there. If you want to have a way to know which profile is selected on the AirPi, you can use the raspivid annotation parameters under EXTRAPARAMS to let raspivid insert the profile number or whatever text you would like into the video stream. On the GroundPi there is currently no display which profile has been loaded.

The BCM GPIO pins are being checked during boot-up, to select a different configuration, simply change the DIP-switch (and power-off and on again if the system was already running during the DIP switch change).


### Wiring:

![DIP-switch wiring](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Software_Advanced_Configuration%20profiles/Dipswitch.JPG)

GPIO 23 (no longer a supported pin) being grounded with a yellow wire to trigger a different configuration 
![Example for using wifibroadcast-2.txt](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Software_Advanced_Configuration%20profiles/15458546532281533341688561787342.jpg?raw=true)