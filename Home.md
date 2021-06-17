![OpenHD Logo](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/Open.HD%20Logo%20Splashscreen/Plain_OpenHD_Logo.jpg)

## Welcome to the OpenHD Wiki!

**For support and further reading:** 
* [OpenHD Forum](https://discuss.openhdfpv.com/)
* Public [telegram](https://t.me/OpenHD_HDFPV) group for lots of immediate interaction
* Please document problems on [github](https://github.com/OpenHD/Open.HD/issues)
* [Facebook group](https://www.facebook.com/groups/956912811789726)
* First Intro to Open.HD from CurryKitten on [youtube](https://www.youtube.com/playlist?list=PL7WaECFssECJWfTc0vKYTfUdH5y8UgdI9)(2 of x parts availible)

**Note:** If you have a problem with a specific version of Open.HD, please check the name of the image you used to burn your SD cards and provide it to us in Telegram so we can help narrow down the cause and find a solution. 

If you don't have or remember the version of Open.HD you used for your SD cards, you can find out what it was by looking in the *root* partition of the image (either connect the SD card it to a Linux machine or connect to the pi via SSH). There will be a file called `/openhd_version.txt` containing the exact version of the image.

*******

### SD card images

SD card images are available on the [Releases tab](https://github.com/OpenHD/Open.HD/releases).

**Note:** If you want a stable image, always look for the one with the green "Latest release" icon next to it, or simply bookmark [https://github.com/OpenHD/Open.HD/releases/latest](https://github.com/OpenHD/Open.HD/releases/latest). 

When there are "beta" or releases candidate images available for testing, they will have an orange "pre-release" icon to them.

"Nightly" images are built from from the current source code in the master branch, they may be unstable or introduce new features that have not been fully tested in the field. 

*******

### [QOpenHD](https://github.com/OpenHD/QOpenHD)

Our new cross-platform FPV and settings app.

Downloads are available [here](https://github.com/OpenHD/QOpenHD/releases) (expand the "assets" arrow if the downloads aren't visible).

* Already installed on your SD card image and runs on your groundpi by setting `ENABLE_QOPENHD=Y`
* Android and Windows supported
* IOS is supported as well but must be distributed differently- ask in telegram
* LInux can be built in QT. Distributions are coming

*******

### Android Custom QGroundControl App 
This is an experimental app for use with ardupilot setups. 6/7 NOTES: 
* WITH OPEN.HD HUD/OVERLAY DATA (This has not been tested very much)
* Added additional items to the OSD overlay including traditional OSD items such as GPS position, voltage current etc...
* Made the OSD a little more elastic.
* [APK download](https://drive.google.com/open?id=1sHjUKq0GJLkRrzAMFJs83avuvvMcVyQd)

*******

### Android [OpenHD RC App](https://github.com/OpenHD/Open.HD_AndroidApp)
* NEW OPEN.HD RC OVER ANDROID HOTSPOT (Un-tethered USB RC App)
This is a really nice feature for those of you who want to have a large ground station with high-gain antennas while having portability with your joystick RC. Thank You User1321 for putting this program together!
* [Youtube Demo](https://youtu.be/HPiHXKv284I)
* [APK download](https://drive.google.com/file/d/1-A_7QH0aTZJu88HlyvOgJslyUW3BBLW-/view?usp=drivesdk)

*******

### Quick Start For the OpenHD Image

- _**IMPORTANT: Read and follow the [wiring instructions](https://github.com/OpenHD/Open.HD/wiki/Hardware-~-Proper-Wiring)**_

1. Download the OpenHD image file from the [releases](https://github.com/OpenHD/Open.HD/releases) page, you want the `img.gz` file not the `.zip` file, nor the Source files.  Most likely you'll want the Buster file (click [here](https://release-openhdfpv.eu-central-1.linodeobjects.com/Open.HD-2.0.8-buster.img.gz) to download directly).
1. Write it onto two (minimum 4GB) SD cards. One for the AirPi and another for the GroundPi. 
    1. **Note**: Use Etcher for writing SD cards, not the new Raspberry Pi image writer, it has some serious bugs at the moment.
1. Insert each SD card into each Raspberry Pi
1. Attach a camera to one Pi
1. Plug at least one Wifi Stick into your GroundPi
1. Attach a screen to the GroundPi
1. Plug one Wifi Stick into your AirPi
1. Apply power to both Pi, per the wiki section on proper power 
    1. **Note**: If you see a blank screen instead of video, double check your wiring, your wifi cards, and your power supply. You may need to solder power to your wifi cards to make them work reliably, or at all (it depends on the card, some require a lot of power).

### Configuration

* Do not change any settings until you know the hardware is setup correctly, you do not need to change the frequency it will automatically pick the right default for the kind of wifi cards you are using

* If everything runs as intended, you can use QOpenHD to change the settings (you can run it on Android/iOS/Windows/Mac/Linux, or directly on the ground station if you have a touchscreen or mouse to use). You can also edit the `openhd-settings-1.txt` file if you remove the SD cards from each raspberry pi and connect them to a desktop PC with an SD card reader.

* See under [configuration options](https://github.com/OpenHD/Open.HD/wiki/Software-~-Basic-configuration-options) and the "Setup Sections" in the sidebar for more info

*******

![OpenHDSetup.png](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/ProgramFlow/OpenHDSetup.png)