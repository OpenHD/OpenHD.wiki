# How to use iNav RC via Serial Protocol with OpenHD.

## SUPPORTED WIFI CARDS (same ones as Ardupilot/Pixhawk).

   #### ALFA-AWUS036NHA ; TPLink-WN722N V1 or any card with Atheros AR9271/AR9271L chipset. 

   #### ALFA-AWUS036ACH or ASUS-AC56 or any card with a Realtek RTL8812AU chipset

([Supported WiFi Adapters](https://github.com/HD-Fpv/Open.HD/wiki/Hardware-~-Supported-WiFi-adapters))
* review your iNav board here before buying and connecting ([iNav boards](https://github.com/iNavFlight/inav/tree/master/docs))
* only uninverted rc serial connections can be made
* recommended and tested baud rate for RC is 115200
* **review the RC General Page in the wiki**

### OpenHD Settings

1. Edit the openhd-settings-1.txt in the boot partition (both AirPi & GroundPi) and set:

    `RC=sumd` Or `RC=ibus`

  ### CTS_PROTECTION=Y or N

    `CTS=Y` Prioritizes RC uplink with RTS Protection frames and results in 10-15% less video bitrate.

    `CTS=N` Prioritizes Video downlink and uses data packets for RC... This might result in small RC glitches which are not usually a problem with GPS autopilots. 


### BAUDRATE

    `FC_RC_BAUDRATE=115200`

2. To enable RC RSSI on the OSD edit the osdconfig.txt on GroundPi and **uncomment**:

     `#define RC_RSSI` line. (Remove the “//” in front of the line)

### iNav Configurator Settings

1. Connect your flight controller to the configurator and open the Ports tab 

2. Turn on “Serial RX” on the Uart you have connected the wire from the AirPi tx pin. Now save settings

3. Open the Configuration tab. Under Receiver Mode select “RX_SERIAL” and the protocol you choose above. Now save settings

### Hardware

1. Connect the AirPi tx pin to your flight controller uart rx pin. This is the same uart you have selected in the configurator. This uart might also be shared and/or labeled as the designated serial rx pin (serial rx, sbus, ppm) it depends on your board. Keep in mind some boards have soft serial capability thereby allowing an uninverted serial connection to be made. **NOTE:** softserial connections are limited to 19200 baud. This limits you to the msp protocol in OpenHD, which is msp v1. Users have had success with msp rc but beware.

2. Test. Power everything while the FC is connected to the iNav configurator and view the receiver tab 

 **NOTE:** Because most users will want telemetry as well as RC via OpenHD: **Serial RX and telemetry are not allowed to share the same uart in the iNAV configurator**. Connect the AirPi rx pin (telemetry) to a different uart than the one you have assigned rc control (serial RX)

![EZ-WBC_iNav_02.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/RC_RC_with_iNav/EZ-WBC_iNav_02_new.jpg)