The android App allows you to modify settings directly in wifibroadcast1.txt on both air and ground Pis, without having to take the cards out of the Pis.
Note that you have to reboot the two Pis after any changes.

The first time, you will have to configure a parameter in wifibroadcast1.txt : "RemoteSettingsEnabled="

It have 3 different modes.

*"1": Constantly enabled.

*"0": Constantly disabled.

*"xx": Disabled by timer (time in sec : 60, 90, 120, ...) if no phone connected.

Because the communication with the App consumes many cpu on a Pi zero, we advice you to set this parameter to "60" if your airPi is a Pi zero.
Note that it should be made on both air and ground Pis.


