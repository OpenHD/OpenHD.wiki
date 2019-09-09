![OpenHD Logo](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Open.HD%20Logo%20Splashscreen/Plain_OpenHD_Logo.jpg)

## Welcome to the wiki!  
**Please read through this page and other sub-pages before you start asking questions on the forum.**


**For support and further reading:** 
* Active RCgroups thread [here](https://www.rcgroups.com/forums/showthread.php?3154184-Open-HD-%28BETA-TESTING%29FPV-Discussion)
* Public [telegram](https://telegram.org) group @OpenHD_May_2019 for lots of immediate interaction
* Please document problems [here](https://github.com/HD-Fpv/Open.HD/issues)

*******
*******
## NEW OpenHD V2.0 RC1.1 
## Google Drive Link to Image
https://drive.google.com/file/d/1a3oD4f7Itrj3qKHXDnSEwQNc_jYbxeAw/view?usp=drivesdk

### Note - Added folder on SD Card with SmartSync and Profile switch wiring)

September 9th, 2019 Release Notes
* Brand new logo and startup.
* Fixed USB tethering.
* UDP Splitter so FPV_VR, Qgroundcontrol or Mission Planner can simultaneously connect to the wireless hotspot.
* Improved RTL8812AU RC/UPLINK.
* Added STBC/LDPC For RTL8812AU.
* Added Hotspot Timeout and set reduced hotspot power.
* Added IP/USB camera features (More info to follow).
* Simplified main settings text file.
* Fixed IMX290 Camera Switcher.
* Fixed IMX290 SmartSync not working.
* Added hidden GPS (first 2 numbers. of Lat/Lon).
* Fixed RTL8812AU RSSI Incorrect values.
* Improved Bandwidth Switcher.


*******
*******

### Android Settings App
This is a recommended app that allows easy settings changes. 
6/7 NOTES: 
* We are looking to have this be the basis of integrating all the settings currently on the openhd app.  Integrating all of those settings is a work in progress... 
* No change to the openhd app
* [APK download](https://drive.google.com/file/d/1_x-5rJb4HEM1ks0UDoWxloJKwE8zt6Jh/view?usp=drivesdk)

*******

### Android Custom QGroundControl App 
This is an experimental app for use with ardupilot setups. 6/7 NOTES: 
* WITH OPEN.HD HUD/OVERLAY DATA (This has not been tested very much)
* Added additional items to the OSD overlay including traditional OSD items such as GPS position, voltage current etc...
* Made the OSD a little more elastic.
* [APK download](https://drive.google.com/open?id=1sHjUKq0GJLkRrzAMFJs83avuvvMcVyQd)

*******

### Android OpenHD RC App
* NEW OPEN.HD RC OVER ANDROID HOTSPOT (Un-tethered USB RC App)
This is a really nice feature for those of you who want to have a large ground station with high-gain antennas while having portability with your joystick RC. Thank You User1321 for putting this program together!
* [Youtube Demo](https://youtu.be/HPiHXKv284I)
* [APK download](https://drive.google.com/file/d/1-A_7QH0aTZJu88HlyvOgJslyUW3BBLW-/view?usp=drivesdk)

*******

### Quick Start For the OpenHD Image
- _**IMPORTANT: Read and follow the [wiring instructions](https://github.com/HD-Fpv/Open.HD/wiki/Hardware-~-Proper-Wiring)**_

* Download the sdcard image and leave it in zip format (do not unzip) 

* Write it onto two (minimum 2GB) SD cards. One for the AirPi and another for the GroundPi. See instructions on [this page](https://www.raspberrypi.org/documentation/installation/installing-images/) on how to write .img files on SD cards. Pi with the camera connected will act as AirPi, without camera will act as GroundPi. 

* Insert each SD card into each Raspberry Pi and boot them up.


### Configuration
* Do not change anything for first tests. The system will start the first time on a frequency in the 2.4GHz band

* If everything runs as intended, put each SD Card in Windows computer or anything that has a text editor (Tablet, Smartphone),and edit openhd-settings-1.txt configuration options. Other options are available osdconfig.txt. **NOTE:** it is good practice to have all settings identical in both sd cards

* See under [configuration options](https://github.com/HD-Fpv/Open.HD/wiki/Software-~-Basic-configuration-options) and the "Setup Sections" in the sidebar for more info

*******
https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/ProgramFlow/OpenHD%20SmartSync%20and%20Profile%20Guide.png

![OpenHD%20SmartSync%20and%20Profile%20Guide.png]
(https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/ProgramFlow/OpenHD%20SmartSync%20and%20Profile%20Guide.png)

*******

![OpenHDSetup.png](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/ProgramFlow/OpenHDSetup.png)