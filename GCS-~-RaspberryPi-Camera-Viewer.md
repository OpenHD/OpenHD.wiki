## Displaying the video stream via _**RaspberryPi Camera Viewer**_

Connect your device either via USB Tethering, Wifi-Hotspot or Ethernet-Hotspot to the GroundPi.

## Android:
[RaspberryPi Camera Viewer](https://play.google.com/store/apps/details?id=pl.effisoft.rpicamviewer2&hl=de)

### App Settings
- Click on the eye icon (on the bottom right)
- Now a debug screen appears, select all on the upper bar, delete all parameters and set:

`udpsrc port=5000 ! h264parse ! avdec_h264 ! autovideosink sync=false`

Set `FORWARD_STREAM=raw` in openhd-settings-1.txt to send a raw h264 stream