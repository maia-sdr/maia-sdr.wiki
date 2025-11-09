This page contains instructions and hints about how to set up a USB Ethernet connection between the ADALM Pluto and different models of Android phones. The [Maia SDR Installation instructions](https://maia-sdr.org/installation/#configure-the-pluto-usb-ethernet) contain some basic information. This page has additional information describes the quirks that apply to different devices.

# Phone as host and Pluto as device

## Google Pixel 9a

With the Pluto connected by USB, go to Settings > Network and Internet > Hotspot and tethering and enable Ethernet tethering. The ethernet interface gets assigned an IP address of the form `10.xxx.yyy.zzz`, so the `iaddrmulti` option in the Maia SDR firmware is not useful. Use a terminal app such as [Termux](https://termux.dev/en/) to get the IP address corresponding to this interface by running `ifconfig` and looking for the IP address for the `eth0` interface. There are strict limitations in the Android in the Pixel 9a, so `ifconfig eth0` or `ip addr` fail. The IP address of `eth0` changes every time that Android is rebooted. If this has changed, you need to update the IP address of the Pluto.

To update the IP address of the Pluto, once Ethernet tethering is enabled, use SSH to connect to `ff80::1%eth0`. This can be done with a dedicated SSH app or by running `ssh root@ff80::1%eth0` in Termux. Use the password `analog` to log in, and then run `fw_setenv ipaddr 10.xxx.yyy.1`, where `xxx` and `yyy` match the values reported by running `ifconfig` in Android. Reboot the Pluto by disconnecting and connecting the USB cable (Ethernet tethering needs to be enabled again in Android after the Pluto is rebooted).

## Xiaomi Mi 11 Lite

See [this post](https://destevez.net/2022/09/connecting-the-pluto-sdr-to-an-android-phone/) for more details. The Ethernet tethering option needs to be enabled in the phone in order for the `eth0` interface to be assigned an IP address. The IP address that gets assigned to the interface is `192.168.xx.yy/24`, where `xx` appears to be chosen randomly every time that the phone is rebooted. The phone seems to ignore the Pluto DHCP server. The `ipaddrmulti` option in the Maia SDR firmware is very useful to get around this difficulty. [Termux](https://termux.dev/en/) can be used on the phone to run `ip addr show eth0` to find the IP that has been assigned to the phone. Once the correct IP is known, the Maia SDR URL can be typed in the web browser (`http://192.168.xx.1:8000`). The web app home screen icon contains the URL, so if the IP has changed, the icon should be deleted and created again.

# Phone as device and Pluto as host

[LeanTRX](http://www.pabr.org/radio/leantrx/leantrx.en.html#plutosdr_usbotg) has some instructions about this set up. Note that it needs a different kind of OTG cable than the phone as host and Pluto as device mode.