Using open.HD on a 5.2 or 5.7 GHz band is a good choice for urban / sub-urban environments having a lot of Wifi stuffed int the small 2.4GHz band.

Here are some tests about 2 cards / dongles.
First test subject **A** was a cheap no-name USB 3.0 wifi dongle (Meross MWA265) with 2 attached RP-SMA connectors and ridiculous large antennas. The second one **B** was a "Taobao Card" bought from AliExpress.

For these tests "openHD-settings-1.conf" was almost default. Relevant exceptions are noticed under "test conditions". LDPC was always enabled - there was no influence to tx power or bandwidth measured.

### **TX output power**
test conditions:
* frequency 5765 MHz
* DATARATE = 5 (24MBit, 16-QAM 1/2 FEC; guessed)
* MCS = N
* power level was measured with a ImmersionRC Power Meter V2 (peak mode) connected witch a 100mm long RG178 pigtail and SMA-SMA adapter

(total bandwidth 17930kbit/s)

| Power Level | Output A | Output B | Remark                           |
|:---:|:---:|:---:|:---:|
| 1  | -9.5 dBm | -4.5 dBm | |
| 10 | -6.3 dBm |  0.0 dBm | |
| 30 | -8.2 dBm |          | |
| 40 |  8.3 dBm |  9.6 dBm | |
| 50 | 12.2 dBm |          | |
| 54 | 14.5 dBm | 20.5 dBm | |
| 60 | 17.0 dBm | 22.2 dBm | A: works well, B: no stable image, transmission errors    |
| 70 | 17.3 dBm | 23.0 dBm | A: works fine, B: almost no image, really high error rate |

Hints:
There is a tiny bug in open.HD v2.0.4 and previous: The AirPI got his power setting from ground parameter. It's fixed for the next version.
The power is only set after a 2nd reboot or power cycle of the wifi card.

### **Bandwidth available**
test conditions:
* frequency 5765 MHz
* indoor, moderate noise on 5.7GHz
* power level = 1
* values are reported in as "total bandwidth" after measurement from AirPi

| Datarate | no MCS/STBC | MCS = Y | MCS + STBC = Y |
|:---:|:---:|:---:|:---:|
| 1 / MCS(0) |  5443 kbit/s |  5816 kbit/s |  5229 kbit/s |
| 2 / MCS(1) |  5283 kbit/s |  9338 kbit/s |  9072 kbit/s |
| 3 / MCS(1) | 10085 kbit/s |  9338 kbit/s |  9072 kbit/s |
| 4 / MCS(2) | 14515 kbit/s | 12327 kbit/s | 14515 kbit/s |
| 5 / MCS(3) | 17930 kbit/s | 14468 kbit/s | 14568 kbit/s |
| 6 / MCS(4) | 25028 kbit/s | 17930 kbit/s | 18417 kbit/s |

Hints:
The values above may differs if the environment is changed. STBC will only work in MCS modes, not in the native ones, so STBC=Y has no effect if MCS=N. Without STBC only one HF path of the RTL8812AU is transmitting. STBC uses both antennas and should be activated only if 2 antennas are attached.
