Using the Open.HD android App for simultaneous AIR GROUND settings
Justin Healey edited this page 2 hours ago · 1 revision

OPEN.HD ANDROID APP SUMMARY

The Open.HD android App allows you to modify settings directly in "openhd-settings-1.txt" on both air and ground Pis, without having to take the micro SD cards out of the Pi (For almost all settings). You can see the app in use on the following youtube video.

* There are planned updates related to ease of use and reliability to ensure air/ground sides do not lose sync with each other, additionally Consti10 (The developer of the very successful FPV_VR Android App) is currently working on merging these functions with the FPV_VR app._

NOTES

You may need to enable "Developer Options" and "Allow 3rd Party Applications" on your android device to install app, Instructions for how to do this can be found Here

Power save mode should not be enabled on your android device as it can cause connection problems.

INSTALLATION/SETUP

Open this link directly on android device and it will download/install.

https://github.com/HD-Fpv/Open.HD_AndroidApp/raw/master/Open.HD_AndroidApp.apk

CONNECTING APP TO GROUND

The app can connect with either Wifi Hotspot or USB tethering (Recommended to use the hotspot) with Raspberry Pi 3b+,3a+, or 3b. Pi 3b+ is recommended because it has an internal dual band 2.4/5ghz radio which can be on the opposite band as your video.
        
USB Tethering is possible however, USB Tethering may not work with a non-cellular Android device as "Tethering" is normally intended to relay 3G/4G Cellular Data so, a stand-alone Android Samsung Galaxy Tab 10 for instance will not allow USB Tethering without cellular_

Default setting WIFI_HOTSPOT=auto which in the case of the Pi 3b+ and 3a+ will always set the band opposite of your main Open.HD video. In the case of Pi 3b the frequency of the hotspot will be distanced from your chosen video frequency.

You should see the SSID "Open.HD" on wireless networks... Tap on that, then enter the following password:

    WiFi SSID= Open.HD 
    Password= wifiopenhd

A screen similar to this screenshot should appear with values loaded (These are "read" from the ground Pi at this moment)

![Screenshot](https://raw.githubusercontent.com/HD-Fpv/Open.HD/master/wiki-content/Screenshots/Screenshot_20190225-020653_OpenHD.jpg)
       

Once connected, it is recommended to try changing a "non critical" setting like Imperial/Metric or Plane/Copter to verify 2-way remote settings are being sent and confirmed...

![](https://raw.githubusercontent.com/HD-Fpv/Open.HD/master/wiki-content/Screenshots/Screenshot_20190225-021030_OpenHD.jpg)


Once settings are synchronized between AIR/Ground a text notification will flash on the screen and the respective settings will go from ORANGE-> RED -> TO GREEN(or sometimes blue for some reason...) Green or Blue indicates both AIR/GROUND are synchronized. The app seems to work best when a few paramaters are set at a time instead of a large number at once. Additionally, sometimes settings do not get sent correctly, if this happens just wait 3-4 seconds then continuously tap "SAVE" repeatedly until the "green" text appears for each item.

Before the first flight/use you should configure on the remote settings in the app or in openhd.settings-1.txt : "RemoteSettingsEnabled="

It has 3 different modes.

"1": Constantly enabled.

"0": Constantly disabled.

"xx": Disabled by timer (time in sec : 60, 90, 120, ...) if no phone connected.

This is default to "1" (Always ON) in order to make first time setup easier.

Because the communication with the App consumes 10-15% cpu on a Pi zero, we advise you to set this parameter to "60 or any seconds" if your airPi is a Pi zero. Note that it should be made on both air and ground Pis or just define this value within the Open.HD app itself then reboot air/ground.

Here is a screenshot of the setting

![](https://raw.githubusercontent.com/HD-Fpv/Open.HD/master/wiki-content/Screenshots/Screenshot_20190225-021440_OpenHD.jpg)


