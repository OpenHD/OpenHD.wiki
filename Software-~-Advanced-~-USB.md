1. It is possible to start RPi without native camera or with single USB or IP camera.
2. WiFi hotspot\USB function was re-done and now it is possible to connect to RPi ground with more that one endpoint device to receive video and mavlink.
3. BandSwitch (20\10\5MHz ath9k only) not blocking anymore switch in case if there no response from air side. It trying to switch BAND during ~4 seconds and if it failed it will try again. But, now it is possible to change band switch position.

___________________________________________________

For single camera you will need to do:
1. Tell to RPi that it must start like Air unit (only on one RPi):
1. Create a file "air.txt" inside FAT32 partition (same folder where you may see openhd-settings-1.txt file)  OR connect GPIO7 to GROUND ( to avoid hardware damage in case of wrong GPIO connection it is recommended to create a file)

2. Configure single camera:
Inside openhd-settings-1.txt change variable from:
SecondaryCamera=No
To:
SecondaryCamera=USB
3. Start Air and ground RPi.
By default inside openhd-settings-1.txt there is already configured pipeline for USB mode:
USBCamera="gst-launch-1.0 videotestsrc ....
4. In boot partition config.txt uncomment line dtparam=i2c_vc=on
It will create test video stream and send it to ground.
As for real hardware:
- Known working IP camera based on IMX291  Hi3516C V300 (IP cameras all different even if they still IP cameras. Some of them send video key frames once per 30 seconds, other each second. So, not all will work)
- Flir module (cant say model exactly)
___________________________________________________
To test camera switch (RPI native camera + virtual USB\IP)
1. Remove "air.txt" file if it was created.
2.  Set:
SecondaryCamera=USB
(Or IP if you have exactly same camera that I have)
3. Enable RC control:
RC=mavlink
4. Enable bandswitcher:
IsBandSwicherEnabled=1
 (important note: to switch cameras it is NOT necessary to have ath9k or configure "PrimaryCardMAC=". It will work without it.)
5. Adjust PWM channel of RC channel that will switch cameras:
In my case:
Camera1ValueMin=700
Camera1ValueMax=1300
#
Camera2ValueMin=1350
Camera2ValueMax=1700
#
Camera3ValueMin=1750
Camera3ValueMax=2200
6. Change RC channel that will switch cameras: (Optional):
ChannelIPCamera=7
___________________________________________________
To test band switcher you must have at least 3 ath9k cards.
One for RPi air, and at least two for RPI ground.
1. Do all that was done for "camera switch" test.
Only difference - "SecondaryCamera=" can be set to:
SecondaryCamera=No.
2. Configure:
PrimaryCardMAC=00126d726127
With MAC address of most powerful WI-FI card that used on the ground RPi.
3. Optionl:
3.1 change:
ChannelToListen2=8
To RC channel that will switch bandwidth  (20MHz\10MHz\5MHz)
3.2 Adjust PWM if they out of range.
Band5Below=1200
Band10ValueMin=1200
Band10ValueMax=1650
Band20After=1650
3.3 Also, it is recommended to change:
#define AXIS7_INITIAL 1000
to
#define AXIS7_INITIAL 1800
Inside joyconfig.txt file (same folder where you may see openhd-settings-1.txt file)
That will let not to change bandwidth  after OpenHD boot.