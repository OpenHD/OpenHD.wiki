## Workflow
If you have never worked with a Pi and or the OpenHD image, the code development and test workflow can be challenging.

* Consider ssh into the pi via wifi or connect with an ethernet cable (details in the wiki)
* The root partition is read-only by default. Type "sudo -s" then "rw" to make the root partition writable
* When compiling directly on pi its recommended to give it an orderly shutdown. Just type "reboot"
* If you look at wifibroadcast-scripts/main.sh you will see how major portions of the project are divided by tty consoles. If you want to view the output of a particular console you can change the default console ( number 13 since its blank) in openhd-settings-1.txt or you can swap between consoles by typing chvt #, for example "chvt 2" to view osd output
* The airpi frame buffer defaults to output nothing. This can be very confusing when trying to view activity on the airpi by plugging in a monitor. In order to turn on the airpi frame buffer you must set "DEBUG=Y" in the openhd-settings-1.txt
* Some programs compile upon boot of the pi. OSD is a notable example. This is so that the openhd-settings are converted to a header file and then compiled.
* The OpenHD Image Builder repository contains important bits of code you might have assumed would be in the open.hd "script" repo. Example of this would be in stage 5 of the image builder and the boot overlay dir which contains almost all of the settings files. 

## Preventing Automatic Restarting of Programs
* To stop the auto restarting of processes ( like video)
   ```bash
   # touch /tmp/pausewhile
   ```

Below are some copied commands to kill functions. This is useful if you plug in a monitor and do not want video to cover the console output on your screen.

* kill OSD so we can safeley start wbc_status
    ```bash
    # ps -ef | nice grep "osd" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    ```

* kill video and telemetry recording and also local video display
    ```bash
    # -ef | nice grep "cat /root/videofifo3" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    # ps -ef | nice grep "cat /root/telemetryfifo3" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    # ps -ef | nice grep "$DISPLAY_PROGRAM" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    # ps -ef | nice grep "cat /root/videofifo1" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    ```

* kill video rx
    ```bash
    # ps -ef | nice grep "rx -p 0" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    # ps -ef | nice grep "ftee /root/videofifo" | nice grep -v grep | awk '{print $2}' | xargs kill -9
    ```

* restart the auto restart of proccesses
    ```bash
    # rm /tmp/pausewhile
    ```

## Quick guide on how to mount an .img file without booting it. 

Inside the .img file there are usually two partitions: /boot partition and the main partition holding operating system , home directory etc. The first one  /boot is possible to mount using different tools in Windows and get to the files. But the second partition will be much more difficult to mount on Windows as it a type of a Linux partition. Therefore in this guide we will show to do it on a Linux box. I did this on CentOS but it can be done on any other.

Get .img file into your linux box. Run this to examine it's contents

```bash
# kpartx -l FILE.img
```

Output will be something like this

loop3p1 : 0 65536 /dev/loop1 8192
loop3p2 : 0 8388608 /dev/loop2 81920

This shows two partitions without creating any loop devices. Now create two loop devices. 

```bash
# kpartx -a FILE.img`
```

They will end up as /dev/mapper/loop0p1 and /dev/mapper/loop0p2. 

The final step is to mount them. Create mount dirs before mounting.

```bash
# mkdir /mnt2/loop1 /mnt2/loop2
# mount -o loop /dev/mapper/loop0p1 /mnt2/loop1/
# mount -o loop /dev/mapper/loop0p2 /mnt2/loop2/
```

Done. You partitions are now accessible under /mnt2/loop1 and /mnt2/loop2

Copy or edit files as needed. You can now unmount the partitions

```bash
# umount /mnt2/loop1
# umount /mnt2/loop2
```

You should now be able to write .img to SDcard and boot into it.
```bash
# sudo dd if=/dev/"your SDcard" of=FILE.img
```
You can find the name of "your SDcard" with :
```bash
# lsblk
```
**don't use sda**, it's your main harddisk and it would be totally erased !!
"your SDcard" should named sdb or sdc or mmcblk0. Try the lsblk command with and without our SDcard to identify its label.

## Quick guide on how to shrink an .img file to the least possible size. 

[PiShrink](https://github.com/Drewsif/PiShrink) is a bash script that automatically shrinks a pi image that will then resize to the max size of the SD card on first boot. This will make putting the image back onto the SD card faster and the shrunk images will compress better.

### Usage
    sudo pishrink.sh [-s] imagefile.img [newimagefile.img]

If the -s option is given the script will skip the autoexpanding part of the process. If you specify the newimagefile.img parameter, the script will make a copy of imagefile.img and work off that. You will need enough space to make a full copy of the image to use that option.
Prerequisites

### Prerequisites 
If using Ubuntu, you will likely see an error about `e2fsck` being out of date and `metadata_csum`. The simplest fix for this is to use Ubuntu 16.10 and up, as it will save you a lot of hassle in the long run.

### Installation
    wget https://raw.githubusercontent.com/Drewsif/PiShrink/master/pishrink.sh
    chmod +x pishrink.sh
    sudo mv pishrink.sh /usr/local/bin

### Example
    user@localhost PiShrink]$ sudo pishrink.sh pi.img
    e2fsck 1.42.9 (28-Dec-2013)
    Pass 1: Checking inodes, blocks, and sizes
    Pass 2: Checking directory structure
    Pass 3: Checking directory connectivity
    Pass 4: Checking reference counts
    Pass 5: Checking group summary information
    /dev/loop1: 88262/1929536 files (0.2% non-contiguous), 842728/7717632 blocks
    resize2fs 1.42.9 (28-Dec-2013)
    resize2fs 1.42.9 (28-Dec-2013)
    Resizing the filesystem on /dev/loop1 to 773603 (4k) blocks.
    Begin pass 2 (max = 100387)
    Relocating blocks             XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
    Begin pass 3 (max = 236)
    Scanning inode table          XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
    Begin pass 4 (max = 7348)
    Updating inode references     XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
    The filesystem on /dev/loop1 is now 773603 blocks long.
    
    Shrunk pi.img from 30G to 3.1G
