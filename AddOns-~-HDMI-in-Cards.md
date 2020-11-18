These adapters will allow you to connect a camera with an HDMI connection, which allows you to use more than just the usual pi camera sensor boards. Depending on the camera, this may give you a much better picture, including support for things like WDR.

All of the small/cheap Toshiba chip boards are very similar, and will support up to 1080p25 or 1080p30 HDMI camera resolution on most of the pi models. 

This is a limitation of the CSI connection between the adapter and the pi. The Raspberry Pi Compute Module boards are technically capable of 1080p60, however the driver needs a minor change to support 1080p60 and that has not be done yet.

**Note:** If your camera only supports 1080p60 or 4k60 output on the HDMI connection, it will not work with any of the Toshiba boards.

### Latency test

This was done by Bortek, using the Auvidea B102 with a Gopro4 camera.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/IBBYN1I1YOU/0.jpg)](https://www.youtube.com/watch?v=IBBYN1I1YOU)

## Camera compatibility

* GoPro4
* SJcam M10
* Hawkeye Firefly 4K Split (~65ms latency on HDMI out, 60ms on analog)

**These cameras do not work!:**

* Samsung NX500 (1080p60, framerate too high)
* Canon EOS M (1080i, interlaced output is not supported by these adapters)

### Settings

They will be autodetected and do not require special settings, but you should still set the resolution and framerate to match your camera in `openhd-settings-1.txt` like this:

    WIDTH=1920
    HEIGHT=1080
    FPS=30
    EXTRAPARAMS="-cd H264 -n -fl -ih -pf high -md 1 -awb off -awbg 1.0,1.0 -ex off"

You may need to change the resolution/framerate on the camera itself so that it does not exceed the capabilities of the adapter board.

## DCDZ HDMI CSI-2 adapter

![dcdz-hdmi-csi.jpg](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/AddOns_HDMI%20in%20Cards/dcdz-hdmi-csi.jpg)

AliExpress link: [DCDZ HDMI CSI-2 adapter](https://www.aliexpress.com/item/4000152180240.html)

Very widely used for OpenHD, but only available through AliExpress and Taobao, so those of you in the U.S. or Europe may have trouble getting them quickly. See the similar geekworm board below, those are available on Amazon.

Has a connector for both the pi zero and full size pi models, none of the other cards do.

## Geekworm HDMI CSI2 adapter

![geekworm-hdmi-csi.jpg](https://github.com/OpenHD/Open.HD/blob/master/wiki-content/AddOns_HDMI%20in%20Cards/geekworm-hdmi-csi.jpg)

Available on Amazon in the U.S., and is similar to the DCDZ adapter above.

Amazon store: [Geekworm HDMI CSI2 adapter](https://www.amazon.com/Geekworm-Raspberry-Supports-1080p25fps-Compatible/dp/B0899L6ZXZ)

Geekworm store: [Geekworm HDMI CSI2 adapter](https://geekworm.com/products/raspberry-pi-hdmi-to-csi-2-adapter-board-with-15-pin-ffc-cable)

Has a connector compatible with the full size pi models.

## Auvidea B102

More info: [Auvidea B102](https://auvidea.eu/product/70502/)

Same basic capabilities as the others, but has a connector compatible with the Pi Zero only.

## Auvidea B101

More info: [Auvidea B101](https://auvidea.eu/b101-hdmi-to-csi-2-bridge-15-pin-fpc/)

Same basic capabilities as the others, has a connector compatible with the full size pi models.

[Technical details](http://www.auvidea.eu/download/manual/B10x_technical_reference_1.3.pdf)

## Lintest Systems PiCapture HD1

More info: [Lintest Systems PiCapture HD1](https://lintestsystems.com/products/picapture-hd1)

This is a more complicated (and expensive) card, it supports HDMI just like the others (with the same limitations), but also supports analog component input, though it is unlikely that any camera worth putting on a drone will have component connections (they were common on HDTVs and DVD players at one point).

The adapter has LEDs that will tell you whether the camera connection is OK.