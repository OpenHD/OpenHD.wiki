## Ground Recording (Video/telemetry/screenshots)

OpenHD automatically stores video and telemetry in a temporary storage while it is being received from the AirPi. Saving screenshots (in 10s intervals) is also possible by setting "ENABLE_SCREENSHOTS=Y" in openhd-settings-1.txt.

NOTE: the video will not have the OSD ovelayed.

To save video, telemetry and screenshots to a USB memory stick, simply plug the usb drive into the GroundPi AFTER you are done flying. After a few seconds, a message should appear and the recorded video will start playing on the HDMI screen while being saved to USB. A message will appear when it is done saving.

With `VIDEO_TMP=memory` recording is limited to ~12 minutes due to the temporary storage being a ram disk. This is the safest and thus recommended option for stability of the system.

You can set `VIDEO_TMP=sdcard`to use the sdcard as storage. The advantage of this option is increased recording time, depending on the size of your sdcard. Boot-up will take a little longer the first time after this option has been set, as the free space on your sdcard is partitioned with a label of “myvideo”. After flying you can insert a usb drive into your GroundPi to download the video. 
OR
You can also remove the sdcard from your GroundPi and access the ”myvideo” (/dev/mmcblk03) partition where you will see a .raw file. This is the stream of raw udp packets received by the GroundPi without encapsulation. VLC should be able to play this file.

There are experimental options to make the “myvideo” partition a fat32 (windows readable) or ext4 (default, recommended for performance) 

**WARNING:** Due to issues with the linux kernel, this may lead to video stuttering badblocks or video freezing. Use a fast sdcard to mitigate this and test thoroughly before flying!