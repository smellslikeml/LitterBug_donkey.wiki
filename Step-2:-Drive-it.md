## Overview
This guide will help you configure your LitterBug to drive and train. Some steps will borrow from the [donkeycar docs](https://docs.donkeycar.com). When you're finished, you'll be able to drive and train your Litterbug anywhere.

## Raspbian image
The LitterBug uses libraries like tensorflow, opencv, etc to operate. The best place to start is to use the donkeycar raspbian image with these libraries already built-in.

First, download the image [here](https://drive.google.com/file/d/1vr4nEXLEh4xByKAXik8KhK3o-XWgo2fQ/view). We suggest using a tool like [etcher](https://etcher.io) since it provides an easy and safe way to write the image to your microSD card. Select the image you downloaded earlier, select your drive (microSD card), and flash. This should take a few minutes.

![etcher](https://etcher.io/static/screenshot.gif)

In case etcher has unmounted your drive after it is done, briefly remove the microSD card and plug back into your computer to read. On the drive, open the boot directory. Make a new empty file called ssh and save it in this directory. Next, make another new file called wpa_supplicant.conf and paste the following:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```

Update the ssid and psk variables with your network name and password. This will help you ssh into your rover.