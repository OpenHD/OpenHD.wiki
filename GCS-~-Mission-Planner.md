### Introduction
Mission Planner (MP) is a Ground Control Station (GCS) software for all types of vehicles based upon the [ArduPilot](http://ardupilot.org/) open source autopilot system, e.g. [ArduPlane](http://ardupilot.org/plane/index.html), [ArduCopter](http://ardupilot.org/copter/index.html), [ArduRover](http://ardupilot.org/rover/index.html) or newest to the family [ArduSub](https://www.ardusub.com/). It is compatible with Windows only. It can be used as a configuration utility or as a dynamic control supplement for your autonomous vehicle. Here are just a few things you can do with MP:
  * Flash firmware (the software) into the autopilot board (i.e. Pixhawk series) that controls your vehicle.
  * Setup, configure, and tune your vehicle for optimum performance.
  * Plan, save and load autonomous missions into the autopilot with simple point-and-click way-point entry on Google or other maps.
  * Download and analyze mission logs created by the autopilot.
  * Interface with a PC flight simulator to create a full hardware-in-the-loop UAV simulator.
  * Monitor your vehicle’s status while in operation.
  * Record telemetry logs which contain much more information than the on-board autopilot logs.
  * View and analyze the telemetry logs.
  * Operate your vehicle in FPV (first person view)

### Setting up bi-directional telemetry with OpenHD.
In order to use MP in conjunction with OpenHD it is necessary to forward all telemetry to the PC. In the course of this walk-through we will choose to do it the most convenient way, namely using the Wifi-Hotspot feature running off the OpenHD GroundPi (of course you can alternatively connect your PC also via USB Tethering, or Ethernet-Hotspot).

**!!! Before we start make sure you have read and followed the section on how to setup [RC with Ardupilot](https://github.com/HD-Fpv/Open.HD/wiki/RC-~-RC-with-Ardupilot). Those things are prerequisites for the following to work properly !!!**

Now, Let's gets get started:

1. Power on your Air and GroundPi

2. Connect to the ground station hotspot. The default SSID is `Open.HD`, default password is `wifiopenhd`

3. Now start MP and choose `UDP` as the method and click connect (the screenshot shows TCP, use UDP instead) 

   ![MissionPlanner_BiTelem_04.JPG](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/GCS_Mission%20Planner/MissionPlanner_BiTelem_04.JPG)   
4. Once the flight controller parameters load you will be able to receive telemetry or change Ardupilot parameters remotely over the connection
   ![MissionPlanner_BiTelem_07.JPG](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/GCS_Mission%20Planner/MissionPlanner_BiTelem_07.JPG)

### Injecting HD-Video into Mission Planner Heads Up Display (HUD)

Forwarding the HD Video stream to MP is a little bit tricky and does not work right out of the box (other than e.g. for QGroundControl). However once you succeed you will have some neat benefits such as stacking the MP HUD on top of your live video. 

Now, Let's do it:

1. In order to display the HD-video we need a third party software named [Gstreamer](https://gstreamer.freedesktop.org/). (Download the 32bit version, since the 64bit version is known to cause issues). You can download it [here](https://gstreamer.freedesktop.org/data/pkg/windows/1.18.0/msvc/gstreamer-1.0-msvc-x86-1.18.0.msi)
2. Now install Gstreamer by choosing the "Complete Install" option. Most preferably install it to `C:\Gstreamer` since it is the default path and some programs depend on the binaries to be found exactly there.
3. Connect to the "OpenHD" WiFi Hotspot.
4. Now start MP. Upon first start it should notify you that a video-stream was detected and advice you to install a missing Add-on. Please follow the dialog and install the component. After the install MP will automatically restart.
5. After the restart, your live HD video stream should show in the HUD window.   
    ![MissionPlanner_VideoHUD_03.JPG](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/GCS_Mission%20Planner/MissionPlanner_VideoHUD_03.JPG)
6. Go ahead and connect the telemetry link by choosing the `TCP` connect option and proceed as described above. 

Have fun! - Fly safe!