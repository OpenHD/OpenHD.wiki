Recommended SRx parameters for MAVlink telemetry ([also see RC with Ardupilot](https://github.com/HD-Fpv/Open.HD/wiki/RC-~-RC-with-Ardupilot)) are:

* `SR1_EXT_STAT`: (voltage, ampere, satfix, sats) 2Hz
* `SR1_EXTRA1`: (roll, pitch) 10Hz
* `SR1_EXTRA2`: (speed) 5Hz
* `SR1_POSITION`: (GPS heading, alt, lat, long) 5Hz

Depending on the serial port used, parameters may also be named SR0_xxx or SR2_xxx. Make sure that the flight control sends out the above telemetry data sets on the appropriate serial port.


