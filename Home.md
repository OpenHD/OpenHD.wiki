![img](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Open.HD%20Logo%20Splashscreen/Open.HD_Logo.png)

## Welcome to the wiki!  
**Please read through this page and other sub-pages before you start asking questions on the forum.**


**For support and further reading:** 
* Active RCgroups thread [here](https://www.rcgroups.com/forums/showthread.php?3154184-Open-HD-%28BETA-TESTING%29FPV-Discussion)
* Public [telegram](https://telegram.org) group @OpenHD_May_2019 for lots of immediate interaction
* Please document problems [here](https://github.com/HD-Fpv/Open.HD/issues)


### Latest OpenHD Image 
This is the required image to run on your raspberry pi. 6/7 NOTES: 
* Various bug-fixes and also trying to synchronize the correct versions of openhd-App and QGC. 
* Corrected and improved some of the explanations on the master config text file.
* Added Read-only file configurations for realtek or atheros setups with & without RC. 
* Also includes transmit power setting for both the Atheros and Realtek cards. 
* [OpenHD image download](https://drive.google.com/file/d/1Fd4x8MMphjaqACwMbamexOlRlX7HPEjl/view?usp=drivesdk)


### Android Settings App
This is a recommended app that allows easy settings changes. 
6/7 NOTES: 
* We are looking to have this be the basis of integrating all the settings currently on the openhd app.  Integrating all of those settings is a work in progress... 
* No change to the openhd app
* [APK download](https://drive.google.com/file/d/1_x-5rJb4HEM1ks0UDoWxloJKwE8zt6Jh/view?usp=drivesdk)


### Android Custom QGroundControl App 
This is an experimental app for use with ardupilot setups.  
6/7 NOTES: 
* WITH OPEN.HD HUD/OVERLAY DATA (This has not been tested very much)
* Added additional items to the OSD overlay including traditional OSD items such as GPS position, voltage current etc...
* Made the OSD a little more elastic.
* [APK download](https://drive.google.com/open?id=1sHjUKq0GJLkRrzAMFJs83avuvvMcVyQd)


![Modified QGC APP with Open.HD Up/Down RSSI and system data overlay](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Screenshots/Screenshot_20190415-224121.jpg)

![Screenshot OSD overlay](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Screenshots/Screenshot_20190609-001044.jpg)

(Modified QGC APP with Open.HD Up/Down RSSI and system data overlay)

### Android OpenHD RC App
* NEW OPEN.HD RC OVER ANDROID HOTSPOT (Un-tethered USB RC App)
This is a really nice feature for those of you who want to have a large ground station with high-gain antennas while having portability with your joystick RC. Thank You User1321 for putting this program together!
* [Youtube Demo](https://youtu.be/HPiHXKv284I)
* [APK download](https://drive.google.com/file/d/1-A_7QH0aTZJu88HlyvOgJslyUW3BBLW-/view?usp=drivesdk)

### Quick Start For the OpenHD Image
- _**IMPORTANT: Read and follow the [wiring instructions](https://github.com/HD-Fpv/Open.HD/wiki/Hardware-~-Proper-Wiring)**_

* Download the sdcard image and leave it in zip format (do not unzip) 

* Write it onto two (minimum 2GB) SD cards. One for the AirPi and another for the GroundPi. See instructions on [this page](https://www.raspberrypi.org/documentation/installation/installing-images/) on how to write .img files on SD cards. Pi with the camera connected will act as AirPi, without camera will act as GroundPi. 

* Insert each SD card into each Raspberry Pi and boot them up.


### Configuration
* Do not change anything for first tests. The system will start the first time on a frequency in the 2.4GHz band

* If everything runs as intended, put each SD Card in Windows computer or anything that has a text editor (Tablet, Smartphone),and edit openhd-settings-1.txt configuration options. Other options are available osdconfig.txt. **NOTE:** it is good practice to have all settings identical in both sd cards

* See under [configuration options](https://github.com/HD-Fpv/Open.HD/wiki/Software-~-Basic-configuration-options) and the "Setup Sections" in the sidebar for more info