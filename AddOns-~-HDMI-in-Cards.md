In some cases instead of Pi camera we might want to input the video signal from an external camera or another video source. For example a GoPro or DSLR camera which has an HDMI output.

* NOTE: That this solutions might add additional latency to the video signal.

## Auvidea B102 (for Pi zero, zero W)
This card is very similar to B101. I have tested it with Pi Zero. It connects directly with supplied cable and works out of the box (tested with EzWFB 1.6RC6 image). See images below. No reconfiguration was need. Just plug and play. Notice though that this applies to GoPro4 and SJcam M10 that I have tested. Unfortunately B102 did not work neither with my Samsung NX500 nor with Canon EOS M cameras. EOS M had an output of 1080i which is not supported by B102. On the other hand nx500 was set to resolution of 1080p which is supported by B102 but the (last) image showen on the display was distorted and flickering. It is due to a frame rate over 30 not being supported by B102 card (in particular Toshiba chip on it). Auvidea confirmed it via email when I have reported the issue to them.

![B102-1.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/AddOns_HDMI%20in%20Cards/B102-1.jpg)
![B102-2.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/AddOns_HDMI%20in%20Cards/B102-3.jpg)
![B102-3.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/AddOns_HDMI%20in%20Cards/B102-3.jpg)

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/IBBYN1I1YOU/0.jpg)](https://www.youtube.com/watch?v=IBBYN1I1YOU)

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/K-vXwZFPys4/0.jpg)](https://www.youtube.com/watch?v=K-vXwZFPys4)


## Auvidea B101 (not for Pi zero)
This is a HDMI to CSI-2 Bridge (15 pin FPC) adapter. The output from this card plug in directly into camera slot on Pi. 

Here is the response (via email) from Auvidea about the supported resolution. "the B101 only supports 1080p25, because this is a limitation of the Toshiba driver in the RPi. However there will be the V20, which has SDI input and it fully emulates the Pi camera. Here 1080p at any frame rate up to 30 Hz is supported. The Pi seems to max out at 47Hz. We are looking at new versions which will have LVDS and HDMI input. The B101 rev 3 supports all Pi A/1/2/3 models, not Pi zero.

Technical details are here http://www.auvidea.eu/download/manual/B10x_technical_reference_1.3.pdf

More info on Auvidea website http://auvidea.eu/


## Lintest Systems PiCapture HD1
This card has been tested by one of the users and reported on the Forum to work Ok. It has both HDMI and Composite inputs. 

- Set your external HDMI camera to 1920x1080 progressive with 25 or 30fps
- Check that the HD1 adapter has correctly detected the above camera resolution (LEDs)
- Set this in wifibroadcast-1.txt:

WIDTH=1920

HEIGHT=1080

FPS=25  #(or 30)

EXTRAPARAMS="-cd H264 -n -fl -ih -pf high -md 1 -awb off -awbg 1.0,1.0 -ex off"

Here is the Youtube video showing the card in action.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/NZZFx7HoXIw/0.jpg)](https://www.youtube.com/watch?v=NZZFx7HoXIw)



More info here:

https://www.rcgroups.com/forums/showpost.php?p=36584377&postcount=1960

https://www.rcgroups.com/forums/showthread.php?2664393-EZ-WifiBroadcast-cheap-digital-HD-transmission-made-easy%21/page131#post36586673

https://lintestsystems.com/products/picapture-hd1

## HDMI to USB adapter

You can find this type of adapter here : https://www.alibaba.com/product-detail/h-264-hdmi-encoder-usb-3_60761456401.html?spm=a2700.7724838.2017203.4.5c6f6f8fpm74mM&s=p

![20181224_131409.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/AddOns_HDMI%20in%20Cards/20181224_131409.jpg)


> Here is tx pipline : nice -n -9 gst-launch-1.0 videomixer name=mix sink_0::xpos=784 sink_0::ypos=480 sink_0::zorder=12 ! omxh264enc control-rate=variable target-bitrate=4000000 ! h264parse config-interval=1 ! fdsink fd=1 sync=false v4l2src device=/dev/video0 ! video/x-raw, width=1024, height=720, framerate=30/1 ! mix.sink_1 v4l2src device=/dev/video1 ! videoscale ! video/x-raw,framerate=30/1,width=320,height=240 ! videocrop left=40 right=40 top=0 bottom=0 ! mix.sink_0 | nice -n -9 /root/wifibroadcast/tx_rawsock -p 0 -b $VIDEO_BLOCKS -r $VIDEO_FECS -f $VIDEO_BLOCKLENGTH -t $VIDEO_FRAMETYPE -d $VIDEO_WIFI_BITRATE -y 0 $NICS

> but first you must change the RPI camera format to RAW (must change driver)

(Thanks to **ArturARM** : 2018/12/28)

