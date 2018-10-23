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

## Configuring & Installing dependencies
Let's start by configuring some settings on the pi. On the pi, run:
```
sudo raspi-config
```
This will send you into a blue background, gray box screen with various settings. Set the following settings:
* **Change the password**: Scroll to the first option _Change User Password_, press enter, enter a new password
* **Enable pi camera**: Scroll to _Interfacing Options_, choose _P1 Camera_, confirm yes
* **Enable I2C**: Scroll to _Interfacing Options_, choose _P5 I2C_, confirm yes
* (Optional for GPS module) Enable Serial: Scroll to _Interfacing Options_, choose _P6 Serial_, select No on enabling the login shell, select Yes on enabling serial port hardware.

After this, return via the _<back>_ option and select _<Finish>_. 

### Installing dependencies
We need to install some software to help interface the PS3 controller with your pi. Follow these instructions to get your controller set up.
First, install some dependencies:
```
sudo apt-get install bluetooth libbluetooth3 libusb-dev
sudo systemctl enable bluetooth.service
sudo usermod -G bluetooth -a pi
sudo reboot
```
Plug in the controller via USB to your pi. Ssh back into the pi, hit your controller's PS logo button and continue with the following:
```
#in the home directory, run

wget http://www.pabr.org/sixlinux/sixpair.c
gcc -o sixpair sixpair.c -lusb
sudo ./sixpair
```
The last line will return a line that reads something like:
```
Setting master bd_addr to XX:XX:XX:XX:XX:XX
```
Copy that bd_addr as you'll need it in the next step
Now you'll use bluetoothctl to pair up your controller:
```
bluetoothctl
agent on
devices
trust <bd_addr>
default-agent
quit
```
Now disconnect your controller from your pi and hit the PS logo button again. Your controller should now be paired to your pi! To check that everything is working correctly, run the following to make sure the controller name exists.
```
ls /dev/input/js0
```
If you run into any issues, the original donkeycar [controller instructions](https://docs.donkeycar.com/parts/controllers/#physical-joystick-controller) have some more details.

### Installing Donkeycar dependencies
Go ahead and clone this repo onto your home directory and cd into it.
```
cd
git clone https://github.com/mayorquinmachines/LitterBug_donkey donkeycar
cd donkeycar
```
Move the `mycar` and `start` directories to your home directory 
```
mv mycar ../
mv start ../
```
now run 
```
cd
pip install -e donkeycar
```



(Optional)
If you've included the gps module, go ahead and run the following. Otherwise skip it.
```
sudo apt-get install gpsd gpsd-clients
sudo killall gpsd
sudo gpsd /dev/serial0 -F /var/run/gpsd.sock
pip install gps
```
If you run into any errors, read adafruit's [installation instructions](https://learn.adafruit.com/adafruit-ultimate-gps-on-the-raspberry-pi/using-uart-instead-of-usb) for more details.
