## Configuration profiles

To quickly change settings on the field, eight different configuration profiles selectable via GPIO pins are supported. This way, DIP switches, 3-way switches or jumpers can be used to change configuration, similar to analog gear.

4 GPIO pins give 16 possible combinations, from wifibroadcast-1.txt to wifibroadcast-16.txt. Just copy over the existing configfile with a new number and make desired changes (e.g. frequency, or camera settings) there. If you want to have a means to know which profile is selected on the AirPi, you can use the raspivid annotation parameters under EXTRAPARAMS to let raspivid insert the profile number or whatever text you would like into the video stream. On the GroundPi there is currently no display which profile has been loaded.

The GPIO pins are being checked during boot-up, to select a different configuration, simply change the DIP-switch (and power-off and on again if the system was already running during the DIP switch change).


### Wiring:

![DIP-switch wiring](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/Software_Advanced_Configuration%20profiles/Dipswitch.JPG)

![Example for using wifibroadcast-2.txt](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Software_Advanced_Configuration%20profiles/15458546532281533341688561787342.jpg?raw=true)