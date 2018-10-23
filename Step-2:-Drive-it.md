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
Install your SD card in your rover's raspberry pi, power up, and wait for it to boot- ~1 minute or so. You'll need to find the ip address for your pi to ssh in. Our favorite way to find that is using nmap! If you're running windows, here are some [instructions](https://geek-university.com/nmap/install-nmap-on-windows/) to install nmap. If you're running OSX you can simply run in a terminal:
```
brew install nmap
```
And for Linux (Debian):
```
sudo apt-get install nmap  
```

After it has installed, in the terminal run:
```
nmap -sP 192.168.0.1/24 
```
or 
```
nmap -sP 192.168.1.1/24
```
depending on your local network. This will scan your local network and return a list of ip addresses for all the your connected devices. Look for the ip that matches a raspberry pi- this will be the ip you'll use to ssh.
Try to ssh into your pi:
```
ssh pi@<YOUR-PI-IP>
``` 
Log in with the default password- "raspberry". Congrats! You've successfully connected to your pi and you're ready to move to the next step. 

## Installing dependencies
We'll need to install a couple more things to get going. 