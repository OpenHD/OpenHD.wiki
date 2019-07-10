Pay attention to the version number of the wifi adapter, manufacturers often use a completely different chipset with a different version number! We highly recommend at least 2 WiFi cards on the GroundPi. This will enable diversity and give you significant gains!

[![](http://img.youtube.com/vi/WOcYTqoSQ68/0.jpg)](http://www.youtube.com/watch?v=WOcYTqoSQ68 "Adrian Chadd Atheros AR9271 Magic")

| Name                     | Dual bands 2.4/5.8 | TX Power | Chip | Diver sity | RC |Notes| Available in 2019           |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| CSL 300Mbit              | X   | 30mW   | RT5572 | X  |    | low range on 5g due to stock antenna     |X|
| ALFA AWUS036NHA          |2.4g | 280mW  | AR9271 |    | X  | 2.3g capable                           |X|
| ALFA AWUS051NH v2        | X   | 330mW  | RT3572 |    |    | stock antenna 5db gain, pattern too flat ||
| ALFA AWUS052NH v2        | X   | 330mW  | RT3572 | X  |    | stock antenna 5db gain, pattern too flat ||
| ALFA AWUS1900            | X   |    ?    | RTL8814 | X  |    | 4 antennas                               |X|
| ALFA AWUS036ACH          | X   |   ?     | RTL8812 | X  |    | 2 antennas                               |X|
| ALFA AWUS036AC           | X   |    ?    | RTL8812 | X  |    | 2 antennas                               |X|
| ASUS USB-AC56           | X   |    ?    | RTL8812 | X  |    | 1 antenna                                 |X|
| Ubiquiti Wifistation     |  2.4g   | >800mW | AR9271 |    | X  | 2.3g capable                           |?|
| Ubiquiti Wifistation EXT | 2.4g    | >800mW | AR9271 |    | X  | 2.3g capable                           |?|
| TPLink TL-WN722N V1      |  2.4g   | 60mW   | AR9271 |    | X  | 2.3g capable                           |X|
| TPLink TL-WDN3200        | X   |        | RT5572 | X  |    |                                          ||
| Rosewill RNX-N600UBE     | X   |        | RT5572 | X  |    |                                          ||
| AW-NU138                 |  2.4g   | 50mW   | AR9271 |    | X  | 2.3g capable, needs good cooling       |?|
| AW-NU137                 |   2.4g  | 70mW   | AR9271 |    | X  | I-PEX antenna connection                 |?|

### **AWUS036NHA**
This adapter is highly recommended as it is easy to find and works well. Ideal for long range as it will provide around 280mW output power. Ranges of several kilometers have been reported (with directional antennas though).
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=G%2Bnb%2FcnfLEByfpIAnz2OrQ%3D%3D&fcc_id=UQ23668)
* [WikiDevi](https://wikidevi.com/wiki/ALFA_Network_AWUS036NHA)

### **Ubiquit Wifistations**
This adapter is quite large, but seems to have a good quality amp on it. Useable TXPower is not yet determined, but should be slightly higher than the AWUSH036NHA.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=KhauP%2FSwGKHZGHiW1vSYvA%3D%3D&fcc_id=SWX-M2USB)
* [WikiDevi](https://wikidevi.com/wiki/Ubiquiti_Networks_WiFiStation_EXT)

### **TL-WN722N V1**
This adapter will provide around 60mW output power. Range should be roughly around 800-1000m with 2.1dbi stock antennas.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=%2BnZ3HSATHmzb0LSclLcZxA%3D%3D&fcc_id=TE7WN722NV2)
* [WikiDevi](https://wikidevi.com/wiki/TP-LINK_TL-WN722N_v1.x)


_**NOTE:**_ There have been reports that the TL-WN722N V1 seems to be replaced by V2 and V3 versions. These new versions use a completely different chipset and are _not_ compatible. Consider asking the seller for the version, if it says "V2" or "V3" on the back of the dongle it's the wrong chipset!

_**NOTE:**_ The PCB antenna causes packetloss and bad reception under certain circumstances. It is recommended to disconnect the antenna by moving the SMD component as shown below:
![TP-Link_722N-mod.jpg](https://github.com/HD-Fpv/Open.HD/blob/master/wiki-content/Hardware_Supported%20WiFi%20adapters/TP-Link_722N-mod.jpg)

### AW-NU138
This adapter is very small, output power about 50mW. The internal antenna can be de-soldered and replaced with an external antenna. Since it's very small it runs quite warm, good cooling is needed.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=ykivyt9MWET01uFkCm0wFQ%3D%3D&fcc_id=TLZ-NU138)
* [WikiDevi](https://wikidevi.com/wiki/AzureWave_AW-NU138)

### AW-NU137
Very similar to the NU138. Reported power is 70mW. I-PEX antenna connector allows for light weight build.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=jytSwagyYGHU0hdXERQMgw%3D%3D&fcc_id=TLZ-NU137)
* [WikiDevi](https://wikidevi.com/wiki/AzureWave_AW-NU137)

### **CSL 300Mbit stick**
This adapter provides around 30mw output power. Range on 5Ghz is not very high, around 200-300m. Stock antennas are not usable on 5Ghz, as they are simple 2.4Ghz 2.1dbi sleeved-dipole antennas.

When used as an Rx dongle, bad blocks can occur when the received signal strength is higher than -20dbm. This can be worked-around by using more than one adapter and pointing antennas in different directions / polarizations.



### **AWUS051NH V2**
This adapter will provide around 330mw output power. Range on 5Ghz is around 800-1000m. Stock antenna is not recommended because they have 5dbi gain, which will give a too-flat radiation pattern.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=Zt%2FSNy554HdjzOSrRCsXWA%3D%3D&fcc_id=UQ205)
* [WikiDevi](https://wikidevi.com/wiki/ALFA_Network_AWUS051NH_v2)


### **AWUS052NH**
This adapter will provide around 330mw output power. This is the same adapter as the 051NH, but with two TX chains. Stock antennas are not recommended because they have 5dbi gain, which will give a too-flat radiation pattern.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=%2Bu5qotWPb%2Bs2uhh6%2B1t9RA%3D%3D&fcc_id=2AB87572)
* [WikiDevi](https://wikidevi.com/wiki/Awus052nh)

## Finding alternatives

In general the WiFi dongles with the following chipsets work:
* Atheros AR9271
* Ralink RT2070, RT2770, RT2870, RT3070, RT3071, RT3072, RT3370, RT3572, RT5370, RT5372, RT3573, RT5572
* MediaTek MT7601

For cheap alternatives check out the usual computer stores and maybe consider Aliexpress. Be a little careful, some cards are of questionable quality. However, often, brandname wifi modules or USB sticks originally made for applications like Smart-TVs etc. are offered for a very good price.


A good way to find out more about wifi sticks and modules offered online is to look for product numbers, chipsets, or even better an FCC ID. With those, try to find high-res internal photos of the cards, to find out the chipset and the amps used.

Search the web for those numbers and also these two very helpful sites:
* https://fccid.io/ (FCC documents which contain internal photos)
* https://wikidevi.com/wiki/ (general infos and sometimes photos)

When you have found photos, google for the numbers on the amps to find a datasheet giving a rough estimate about the expectable output power.

It would be nice if you report back your findings in case you tried a wifi card that is not listed here.


## External amp
Another way to increase output power is to use a low-power wifi stick combined with an external amp like this "2W" amp:

https://www.banggood.com/2_4G-2W-Radio-Signal-Booster-Antenna-Feeder-For-DJI-Phantom-Multirotor-TX-Extend-Range-p-986756.html?rmmds=search

Real output power is around 600mW with a low-power AR9271 stick.