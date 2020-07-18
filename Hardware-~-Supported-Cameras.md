
* **Pi Zero requires a different camera adapter cable**

For using 3rd party cameras via HDMI please refer to the [HDMI-in cards](https://github.com/HD-Fpv/Open.HD/wiki/AddOns-~-HDMI-in-Cards) Section

If you have tested a camera, please let us know how it performs by filling out this [form](https://docs.google.com/forms/d/e/1FAIpQLSc9hSLo_BCuiZAzI6lTYKBLIlI07JjcbsiVbniP8zyEAgg8Aw/viewform).
We will add the results to the camera matrix.



| Name                     | Connection | Sensor | Resolution | FPS | Price | Notes | 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|     
| [Pi Cam V1](https://www.raspberrypi.org/documentation/hardware/camera/)|   CSI  | OV5647 | 1080p | 30-90 | $25 | FPS depends on resolution |
| [Pi Cam V2](https://www.raspberrypi.org/documentation/hardware/camera/)|   CSI  | IMX219 | 1080p | 30-90 | $25 | FPS depends on resolution |
| [Pi Cam HQ](https://www.raspberrypi.org/documentation/hardware/camera/)|   CSI  | IMX477 | 1080p | 30-120 | $50 | FPS depends on resolution |   
| [Veye/Innomaker 290](https://www.inno-maker.com/product/mipi-cam-290)|   CSI  | IMX290 | 1080p | 30 | $90 | Amazing in low light |
| [Hawkeye Firefly Split Mini Version 4K](https://www.fireflycameras.com/products/hawkeye-firefly-split-mini-version-4k-170-degree-hd-recording-dvr-fpv-camera-wdr-single-board-built-in-mic-low-latency-tv-output-for-rc-drone-airplane)|   HDMI  | CMOS | 1080p | 60 | $75 | Good WDR, Onboard Rec | 
| [Logitech C920](https://www.logitech.com/en-gb/product/hd-pro-webcam-c920)|   USB  | -- | 1080p | 30 | $95 | Reportedly "low" latency for usb |
| [Hi3518](http://www.hisilicon.com/en/Products)|   IP  | -- | 1080p | 30 | -- | h264/h265 |
| [C1 Micro](https://www.kurokesu.com/shop/cameras/CAMERA_C1_MICRO_M12)|   USB  | AR0330 | 1080p | 30 | €112 | h264, 12g weight |
| [C1](https://www.kurokesu.com/shop/cameras/CAMUSB1)|   USB  | AR0330 | 1080p | 30 | €100 | h264 |
| [C1 Pro](https://www.kurokesu.com/shop/cameras/CAMERA_C1_PRO)|   USB  | IMX290 | 1080p | 30 | €139 | h264 |
| [e-con Hyperyon](https://www.e-consystems.com/usb-cameras/imx290-low-light-usb-camera.asp) | USB  | IMX290 | 1080p | 60 | $240 | h264, WDR/HDR |
| [FF Split](https://a.aliexpress.com/_BPMdpz) | HDMI | Unknown | 4k | 60 | $70 | WDR, HDMI-CSI board |

* Resolutions are maximum, which might not be ideal for performance 
* Higher FPS is possible in certain cases with some cams 
* HDMI connection implies the use of an HDMI adapter card and incurs additional latency   
* Many users report success with HDMI adapter cards and cameras with low latency hdmi out. GoPro and similar are popular and offer perhaps some of the best image quality at the expense of greater size, weight, cost and latency

### Latency considerations

When very low latency is required, every part of the system from glass-to-glass must be carefully chosen and tuned. In some cases a particular combination of SBC+camera sensor may be required.

Generally, there must be an h264/h265 encoder inside the camera board itself, or there must be a CSI connection between the sensor and the SBC to ensure that frames are transferred and encoded as fast as possible.

Some USB 3.0 cameras *might* be capable of ultra-low latency when paired with a suitable SBC with a zero-copy video processing pipeline, but in most cases USB cameras are only suitable when they have an internal h264 encoder.

IP cameras are not specifically designed for low latency, and many of them have latency upwards of 500ms+, but there are specific cameras available for purchase that have reasonable latency closer to 100-200ms.

### Logitech C920

Note that in recent years Logitech has been removing the h264 encoder from all of their webcams, if you buy one new it may not actually have an h264 encoder inside and that would prevent it from being used properly in OpenHD.

### C1 series from Kurokesu

These are exceptionally well made USB h264 cameras built with high quality sensors and a Sonix chip to handle image processing and h264 encoding. Latency is reported to be 90-125ms minimum.

### [e-con Systems Hyperyon](https://www.e-consystems.com/usb-cameras/imx290-low-light-usb-camera.asp)

A USB h264 camera with an IMX290 sensor and an onboard ISP tuned for low light, also supports HDR/WDR. Should work with every board supported by Open.HD, including the Nanopi series. It is expensive, but may be useful to someone.

Comes with an M12 lens with 132° FOV. 

There are 2 boards, one with the camera sensor 40 mm x 25 mm, and the other 25 mm x 65 mm board contains the encoder and USB connector, the total weight for everything is 37.5g.

### [FireFly Split](https://a.aliexpress.com/_BPMdpz)

An HDMI camera specifically designed for drones, has onboard recording to MicroSD on the camera itself, WDR support and weighs 60g.

Be aware that some of these cameras have been shipped without HDMI output, however the link above is reported to be the correct HDMI model.

**Note**: to use this camera for Open.HD you need an [HDMI-CSI adapter board](https://github.com/OpenHD/Open.HD/wiki/AddOns-~-HDMI-in-Cards). Be aware that while the camera itself can do 4k resolution, the Raspberry Pi is not capable of encoding 4k video. However some other boards supported by Open.HD like the Jetson Nano can handle it.