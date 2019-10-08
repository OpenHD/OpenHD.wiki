## Setting up telemetry and OSD

- NOTE: with ardupilot you may need to enable certain "stream rate" parameters on the flight controller. More information is available on the rc with mavlink page of this wiki

### 1. configure general OSD and telemetry parameters in openhd-settings-1.txt (both on AirPi and GroundPi)

- Set the Pi's serial port baudrate to the same baudrate as the serial telemetry data stream coming from the flight control. E.g. `FC_TELEMETRY_BAUDRATE=57600` if your flightcontrol sends it's telemetry data using 57600 baud.

- For the onboard Pi serial port leave default `FC_TELEMETRY_SERIALPORT=/dev/serial0`, if using an external USB2Serial adapter, set `FC_TELEMETRY_SERIALPORT=/dev/ttyUSB0`

- If you want to connect your flight controller to the AirPi and use wifibroadcast for telemetry transmission, leave `TELEMETRY_TRANSMISSION=wbc`

- If you have some other means of transmitting the telemetry to the ground (e.g. an LRS with serial downlink or 3DR dongles) choose `TELEMETRY_TRANSMISSION=external` to receive the telemetry stream on the ground Pi serial port. If using external telemetry transmission, also configure `EXTERNAL_TELEMETRY_SERIALPORT_GROUND=` and `EXTERNAL_TELEMETRY_SERIALPORT_GROUND_BAUDRATE=`

### 2. Configure telemetry protocol and OSD options in osdconfig.txt (only on the GroundPi)

- Choose the telemetry protocol used, Mavlink is default, other options supported are Frsky and Lightweight telemetry (LTM). E.g.: `#define LTM`

- Choose graphical OSD options you would like to have enabled in osdconfig.txt. Should be self-explanatory.

Note: Inav users must enable the Compass by settings COMPASS_INAV=true

Generally, try to configure your flight control so that it does not send out unnecessary large amounts of data to keep the packet rate as low as possible.

The received telemetry data stream will also be saved in text and raw form to an USB memory stick automatically for later review.


### 3. Wiring
- Connect the serial port TX pin of your flight controller to the serial port RX pin on the Pi. _**WARNING:**_ The Pi uses 3.3V logic level on the serial ports, make sure your flight control also uses 3.3V. 5V might destroy the Pi serial port! So don't connect the + 5V ! (See [https://pinout.xyz/](https://pinout.xyz/) for pinout).
![RaspberryPi_Pixhawk_wiring1.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Software_Advanced_Bidirectional%20telemetry/EZ-WifiBroadcast_PixHawk_Pinout_sm.jpg)

- For a Pixhawk follow this link ([http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html)).



Example of a Pi zero W H (H for already soldered hat) connected with a PixHawk 3 Pro :

![Yes21_airPi_Pixhawk_wiring.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Software_Advanced_Telemetry%20and%20OSD/Yes21_airPi_Pixhawk_wiring.jpg
)
- For Cleanflight/Betaflight/Inav/etc.: Do not send an inverted serial signal, the Pi doesn't support this. When using a Naze32 clone with softserial, disable this on the CLI with e.g. `set telemetry_inversion = OFF` (may differ depending on firmware used)

- Power the system up, you should see the received data and decoded data counters for telemetry (last two numbers in the RSSI display in the upper left corner) increasing. If the first number stays at zero, there is no telemetry being transmitted/received, re-check wiring, baudrate and flight control settings in that case. If the first number increases, but the second number stays at zero, there is data being received, but it cannot be decoded, usually this is caused by wrong baudrate settings or wrong telemetry protocol chosen.


***

# OSD RSSI and packet display

![OSD](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Software_Advanced_Telemetry%20and%20OSD/OpenHD_OSD-Numbered.png)

| Number | Desciption|
|:------:|:----------|
|1       | Best signal strength received from all cards (in the example above, card Rx3 has the best signal strength).|
|2       | Bad blocks/visible glitches counter & Percentage indication- With stock settings, one "block" consists of 8 data and 4 FEC packets, thus allowing for a maximum of 4 lost packets without the badblock counter increasing (and visible glitches appearing) |
|3       | Lost packet counter & Percentage indication |
|4       | "FEC/packetloss display". Lost packets per block. Green (or low): no packetloss. Yellow (or medium): packetloss is occuring, but still being corrected by the FEC (i.e. not enough to lead to visible glitches yet). Red (or high): heavy packetloss with visible glitches |
|5       | RSSI value from Mavlink telemetry data, i.e. non-WBC R/C RSSI |
|6       | Video bitrate (the bitrate that raspivid has been set to). Number in parentheses is the maximum available bitrate that was measured |
|7       | Injection fail count. Increased whenever the TX card could not inject data because the channel was already occupied |
|8       | FEC packets skipped count. Increases whenever the TX had to skip FEC packets because the channel was already occupied | 
|9       | Live video bitrate, i.e. the amount of video data per second that is currently being received |
|10      | CTS mode |
|11      | lost packets for R/C and telemetry uplink |
|12      | signal strength for uplink |
|13      | CPU load/temperature of AirPi |
|14      | CPU load/temperature of GroundPi |
|15      | GPS Heading in degrees *Not Displayed |
|16      | GPS Speed |
|17      | GPS height (MSL) *Not Displayed|
|18      | Climb/Fall rate in m/s |
|19      | Airspeed |
|20      | Flight Timer |
|21      | Distance to Home/Starting point |
|22      | GPS Latitude |
|23      | GPS Longitude |
|24      | Flight mode |
|25      | Aircraft's Battery voltage |
|26      | Aircraft's Battery Live Amperage Reading |
|27      | Number of GPS satellites acquired & "HDOP" 3D Fix Value |
|28      | Signal strength and number of lost packets with percentage loss for each individual RX cards |
|29      | Compass |
|30      | Mah Total Amperage used |
|31      | Battery Indicator |
|32      | Speed Ladder |
|33      | Home Arrow |
|34      | Altitude Ladder |
|35      | Artificial Horizon (with ladders enabled) |


