### Read these instructions carefully and follow them! You'll very likely run into all kinds of strange problems, crashes, unstabilites, packetloss, bad blocks and glitches if you don't!

YOU NEED TO SUPPLY BOTH THE RASPBERRY PI AND THE WIFI CARDS WITH STABLE 5 VOLTS!

- use short wires
- use wires with atleast 20AWG gauge (0.5mm²)
- solder _everything_, _avoid_ any USB cables or plugs (except on the 036NHA)
- use a quality BEC with atleast 3A
- consider adding low-ESR electrolytic caps near the wifi cards and Pi
- do _not_ use USB power banks
- do _not_ use the micro USB socket for power supply
- power through the GPIO pins
- make sure the camera cable is properly seated on both ends
- secure the camera cable with some tape or a drop of hotglue
- make sure the Raspberry and wifi cards don't get hot, consider heatsinks
- Keep the antenna away from the camera and camera cable
- The Raspberry (and/or maybe the cam and it's cable, needs to be further investigated) seem to affect both 433Mhz,868Mhz LRS and also GPS reception, consider some seperation or shielding of the components

![Wiring-Pi0_sm.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/Hardware_Propper%20Wiring/Wiring-Pi0_sm.jpg)
![Wiring-Pi3_sm.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/Hardware_Propper%20Wiring/Wiring-Pi3_sm.jpg)
![Wiring-052nh.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/Hardware_Propper%20Wiring/Wiring-052nh.jpg)
![Wiring-Pi1B.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/Hardware_Propper%20Wiring/Wiring-Pi1B.jpg)

Example of a groundPi powered through GPIO (+ 5V -> pin 4 / ground -> pin 6) :

![groundPi_power_wiring.jpg](https://github.com/bortek/EZ-WifiBroadcast/blob/develop/wiki-content/Hardware_Propper%20Wiring/Yes21_groundPi_power_wiring.jpg)

The 3A BEC can also power a 7" HDMI screen with a micro USB connector.

