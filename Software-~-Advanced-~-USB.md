1. It is possible to start RPi without native camera or with single USB or IP camera.
2. WiFi hotspot\USB function was re-done and now it is possible to connect to RPi ground with more that one endpoint device to receive video and mavlink.
3. BandSwitch (20\10\5MHz ath9k only) not blocking anymore switch in case if there no response from air side. It trying to switch BAND during ~4 seconds and if it failed it will try again. But, now it is possible to change band switch position.

___________________________________________________

### For a single USB camera

Set your air pi to start as an air pi even though no pi camera is connected. Create a file called `air.txt` on the Fat32/OPENHD partition (same folder where `openhd-settings-1.txt` is located)

Inside openhd-settings-1.txt change variable from:

    SecondaryCamera=No
    IsCamera1Enabled=0

To

    SecondaryCamera=USB
    IsCamera1Enabled=1

Now turn on the air and ground RPi.

By default inside `openhd-settings-1.txt` there is a preconfigured pipeline for a video test pattern so you do not have to connect a real camera just for testing.

    USBCamera="gst-launch-1.0 videotestsrc... 

For connecting a real camera, you can either use a USB camera with an h264 encoder inside, a FLIR ONE, or an IP camera. You can find a few examples on the camera page.

__________

To test the camera switching system (RPI native camera + virtual USB\IP)

Remove "air.txt" file from Fat32/OPENHD partition, if it was created

Change the `openhd-settings-1.txt` file as follows:

    SecondaryCamera=USB

Enable RC control:

    RC=mavlink

Now enable the band switcher:

    IsBandSwicherEnabled=1

*Important note: to switch cameras it is NOT necessary to use Atheros cards or to configure `PrimaryCardMAC=`. It will work without it.*

Adjust PWM channel of RC channel that will switch cameras

    Camera1ValueMin=700
    Camera1ValueMax=1300
    Camera2ValueMin=1350
    Camera2ValueMax=1700
    Camera3ValueMin=1750
    Camera3ValueMax=2200

Change the RC channel that will switch cameras (optional):

    ChannelIPCamera=7

### Bandwidth switching (5mhz/10mhz/20mhz)

To test the band switcher, you must have at least 3x Atheros cards, one for air, and at least two for ground.

Do all that was done for "camera switch" test, then set:

    SecondaryCamera=No
    PrimaryCardMAC=00126d726127

Make sure that matches the MAC address of best powerful wifi card on the ground side, for example if you have 1 TP-Link and 1x Wifistation, use the mac address of the Wifistation card. 

Optionally, you can change the RC channel that will switch bandwidth:
    
    ChannelToListen2=8

You can also Adjust the PWM values if they are out of range for your TX:

    Band5Below=1200
    Band10ValueMin=1200
    Band10ValueMax=1650
    Band20After=1650

Also, it is recommended to change this in `joyconfig.txt`:

    #define AXIS7_INITIAL 1000

To

    #define AXIS7_INITIAL 1800

That will prevent bandwidth from changing at boot time.