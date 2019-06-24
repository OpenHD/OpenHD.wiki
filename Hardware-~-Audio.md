Audio over OpenHD features the ability to transmit audio and output over analog, HDMI or set to auto detect. 
USE ONLY WITH PI2 or PI3 Air.

### Microphones for Airpi

Currently 3 tested options

* A linux compatible 3.5mm audio in/out usb stick with separate cctv style 5v or 12v powered mic. (best option)
* The small all in one mic (smallest but poor/very low volume)
* Logitech c920 webcam (great audio input/output and if the webcam part of the video feed can be eventually matured it should be plug and play for video/audio)

![microphones.png](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Hardware_Audio/microphones.png)

### Speaker for Groundpi

For hardware you can use the 3.5 jack output or hdmi output. Just set the settings below.

openhd-settings-1.txt file set audio out:

Note: Make sure "isaudiotransferenabled= set to 1 (ON)

#0 Auto, 1 Analog, 2 HDMI

DefaultAudioOut=2

IsAudioTransferEnabled=1

MicBoost=75

SpeakersLevel=75