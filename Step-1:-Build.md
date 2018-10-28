# Building the Rover

## Overview
This guide is a modification of the original [donkeycar build docs](https://docs.donkeycar.com/guide/build_hardware/) to build a the larger rover body of the LitterBug rover.

## Hardware and Materials
* [Raspberry Pi 3](https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92/ref=sr_1_3?s=pc&ie=UTF8&qid=1538846565&sr=1-3&keywords=raspberry+pi+3)
* [PCA9685 Servo Board](https://www.amazon.com/PCA9685-Integrated-Circuits-Channel-MakerDoIt/dp/B07D6SXDJT/ref=asc_df_B07D6SXDJT/?tag=hyprod-20&linkCode=df0&hvadid=241907595991&hvpos=1o1&hvnetw=g&hvrand=8422763163653822305&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9031493&hvtargid=pla-492204516657&psc=1)
* [Picam (Night cam or regular)](https://www.amazon.com/Raspberry-Vision-Camera-Quimat-Embedded/dp/B06XTP23LH/ref=sr_1_1?ie=UTF8&qid=1538872069&sr=8-1&keywords=pi+cam+night)
* RC car (more on that below)
* [PS3 SixAxis controller](https://www.amazon.com/Sony-Playstation-Dualshock-Controller-Black-3/dp/B00CUKPSGO/ref=sr_1_5?ie=UTF8&qid=1538846788&sr=8-5&keywords=ps3+sixaxis+wireless+controller)
* [20KG servo](https://www.amazon.com/gp/product/B073F92G2S/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* RGB LED (1) plus 330 ohm resistors (3) 


**Solar Power (Optional):**
* [Solar panel](https://www.ebay.com/itm/6W-12V-Solar-Cell-High-Quality-Monocrystalline-Solar-Panel-DIY-Solar-Battery/172740071920?hash=item28381c51f0)
* [Solar charge controller](https://www.ebay.com/itm/3A-6V-12V-PWM-Solar-Panel-Light-Controller-Battery-Charge-Regulator-SX01/182015445524?epid=1457347367&hash=item2a60f74a14:g:If8AAOSwFqJWtkxj:sc:USPSFirstClass!94596!US!-1)
* [Lithium Ion rechargeable battery](https://www.ebay.com/itm/3-7V-1200mAh-603450-Li-Polymer-Li-Po-Rechargeable-Battery-XH-2P1-0-Connector-GPS/192143348021?hash=item2cbca2d135:g:hX8AAOSwmgJY2-5R)
* [PowerBoost 500](https://www.adafruit.com/product/1903)

**Extra Sensors (Optional):**
* [GPS module](https://www.adafruit.com/product/746)
* [Accelerometer](https://www.adafruit.com/product/2019)
* [PIR motion sensor](https://www.adafruit.com/product/189)

**Materials:**
* Plenty of breadboard cables, solder + soldering iron, machine screws (3mm and 2.5mm), and metal wire
* metal rod
* 3D printer
* One 12X12 acrylic panel (sturdier, more aesthetic) or cardboard clip board (cheaper, easier to drill)
* Drill, screwdriver


## Choosing a Body

Donkeycars are usually built using 1/16 scale "ExceedRC" brand rc cars as described in the donkey car build docs. For this project, you'll want to use a larger, more powerful rc car. We recommend going for a 1/10 scale rc car, preferably a "crawler" type rc car with some clearance underneath. This will allow the LitterBug to
crawl over rough uneven terrain like sand, dirt, etc.

Some rc cars you can buy:
* [Exceed RC 1/10 scale off-road rc car](https://www.amazon.com/Exceed-RC-Electric-Monster-Control/dp/B07D954HCN/ref=sr_1_17?ie=UTF8&qid=1538844976&sr=8-17&keywords=exceed+rc+1%2F10)
 _(more affordable version)_
* [Everest Gen7 sport 1/10 scale crawler](https://www.amazon.com/Redcat-Racing-Everest-SPORT-Crawler/dp/B077PYN8D9/ref=sr_1_1?ie=UTF8&qid=1538845469&sr=8-1&keywords=everest+sport+gen+7+rc+car)
_(more expensive but excellent throttle control)_

The most important part to keep in mind is the car's ESC. Make sure it is a brushed ESC that takes the standard RC 3-pin control signal (RC PWM style). If you choose to go with a more affordable body, you can upgrade the ESC to a crawler ESC like [this one](https://www.redcat.toys/Redcat-Racing-HX-1040-CRAWLER-Electronic-Speed-Con-p/HX-1040-CRAWLER.htm) to benefit from improved throttle control.

## Prepping the car body

**For acrylic panel:**
Cut the 12X12 panel into three pieces- one large piece in the center and two equal sized slivers on each end like shown in the picture below. The slivers will be used for side panels to protect the electronics from the environment. If you got the solar power extras, you can use the solar panel width to measure the width of the base panel. The exact dimensions of each piece should be:

* Base- width: 170 mm, height: 200 mm
* Side panels (2x)- width: 67.4 mm, height: 200 mm

These dimensions are assuming you are using a solar panel with dimensions of 170 X 200 X 3mm. The LitteBug roll cage has been designed with these dimensions in mind. If you choose to go with a solar panel of a different dimension, you can modify the roll cage file accordingly.

![measure against solar panel](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/measure_against_panel.jpg?raw=true)

For cardboard panel:
Using some nose pliers, remove the hardware on the clipboard. Shorten the height of the clipboard to accommodate the longest length of your rc car base. The width of a standard clipboard should be wide enough to fit the roll bar cage snuggly. If this is not the case, you can modify the roll cage file accordingly.

![cardboard base version](https://hackster.imgix.net/uploads/attachments/577534/image_from_ios_(1)_rlysz77X9v.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

Remove the decorative top of your rc car. Usually this is secured by some pins - keep these around to secure the
platform and electronics to the car later. Your car should have four pegs used to secure the decorative top. Trace the location of these pegs onto the large cardboard/ acrylic base for your car and drill appropriately sized holes. 

![drill peg holes](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/drill_peg_holes.jpg?raw=true)

Check to see if your base fits correctly onto the car. You can secure the board down later using the pins you saved earlier.

![mount](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/mount.jpg?raw=true)

Identify your car's ESC- looks like a large heatsink with a switch and two cables (normally colored red, white, and black). Detach the two cables from the ESC and mark on your base the approximate location. Drill a hole large enough to pull these two cables through to the other side of the base- you'll connect these cables to the servo hat later to control the rc car.

Next, layout all the boards you'll want to mount on the base- the raspberry pi, servo hat, and extra sensors( solar controller, powerboost 500, and battery).

![arrange your boards](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/arrange_boards.gif?raw=true)

With a marker, map out where the screwholes should go and drill. We recommend placing the raspberry pi by the front of the car and the servo hat close to the larger hole with the cables so its easier to wire. Screw down each board with appropriately sized machine screws and nuts to secure them. We used a screw set like [this](https://www.google.com/aclk?sa=L&ai=DChcSEwjK0IO91ozeAhUEquwKHQLoB8QYABABGgJwag&sig=AOD64_3oV4febQ5xuSZWz6VV1JGLMM8nmQ&ctype=5&q=&ved=0ahUKEwjK2P281ozeAhWRHXwKHfP4AL8Q9aACCDQ&adurl=). Use the 2.5mm screws for all the boards. 

![drill component holes](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/drill_component_holes.jpg?raw=true)

Secure your base with all the components screwed in place onto the rc car body's pegs with the hairpin like pins you removed earlier. To get all the components ready to wire, we glued on a tiny breadboard in a corner of the base. 

## Wiring

The PCA9685 servo motor driver board is I2C controlled. Connect the VCC and GND to a ground pin and 5V pin on the pi. Connect the SDA and SCL pins to the corresponding SDA and SCL pins on the pi (GPIO Pin 2 and GPIO pin 3 respectively). Then take the two wires from the rc car and plug them into the servo board. You should use channels 0 and 1 (printed on the board). Sometimes the colors match exactly -follow that pattern if that's the case. Otherwise, the darkest color is typically the ground pin which should be matched up to the darkest color on the servo board. Plug in the 20 Kg servo into channel 2 in the same manner.

![servos](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/servo_hat_bb.png?raw=true)
As shown above, throttle servo gets plugged to channel 0, steering servo plugged to channel 1, and scoop servo to change 2.

If you've included the extra sensors, follow this wiring diagram to plug them all together.

![litterbug sensors](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/LitterBug_sensors_bb.png?raw=true)
<picture>

Also, if you've decided to go solar for the pi, follow this diagram for solar power wiring.

![solar raspi](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/solar_raspi.jpg?raw=true)

## 3D printed components

Go to the [cadfiles directory](https://github.com/mayorquinmachines/LitterBug_donkey/tree/dev/cadfiles) of this repo and download the roll bar cage stl files (front and back) to print. They should take ~3-4 hours for the front piece, 2-3 hours for the back so we recommend printing overnight. We also recommend printing with supports for the front piece, skip it for the back piece. PETG is a good choice for the filament as it can take a beating.

You'll notice that there are some slits on the sides and tops of the roll bars. You can squeeze the solar panel and acrylic panels in these slits if you've chosen to go with these components. To secure the components even more, you can squeeze some silicone in the slits. You should now have a body that looks like this:

![acrylic solar top](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/top_acrylic_solar.png?raw=true)

and like this:

![inside acrylic solar top](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/inside_acrylic_solar.png?raw=true)

If you've skipped those pieces, you can simply bolt down each leg of the roll bars to the acrylic/cardboard base. 

Line up the roll bars, mark the screw holes, drill, and screw in place using 3mm size screws.

You'll notice the front roll bar has some mounting holes. Screw your picam of choice to the front. If your camera has lights to each side, those can be covered by the LitterBug's "eyebrows". The hole at the top is for the motion sensor if you added it. Pass the sensor underneath the roll bar and push through until the white half dome protrudes from the top. We recommend the pins of the motion sensor are facing the back roll bar so that the cables can reach your pi and breadboard a little better.

![camera and motion mount](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/camera_motion_mount.jpg?raw=true)

Next, print all the components for the scoop, which are the rest of the files in the [cadfiles directory](https://github.com/mayorquinmachines/LitterBug_donkey/tree/dev/cadfiles). The scoop file takes the longest, so save that one for overnight! Print the bumper and arms with supports. You can clean off the extra material with pliers or chisel it away with a Dremel tool.

Note: regarding the bumper, you may have to modify the pegs that screw onto the body to fit your car.

Remove your car's bumper and replace it with the print, using the same screws.

![screw bumper](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/screw_bumper.jpg?raw=true)

Note, you may have to modify the pegs that screw onto the body to fit your car. This bumper was designed for the Everest Gen 7 sports 1/10 scale car and may not be the same for other rc cars. The 20 Kg servo will be placed in the gap between the bumper and the body's frame as shown below:

![servo placement](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/servo_placement.jpg?raw=true)

Each arm has a hole the size of the tabs on the hinges of the bumper. Insert the tabs and align the holes together. Screw each respective arm to its corresponding hinge tab on the bumper as shown below.

![screw arms](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/screw_arms.jpg?raw=true)

Make sure that the gaps on the elbow of each arm are facing inward toward each other - this is where you'll attach the metal rod in a moment. Screw the scoop to the ends of each arm.

![screw scoop](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/screw_scoop.jpg?raw=true)

Now that there is some tension between each arm, cut the rod to the appropriate length (around x mm) and place it between the dips in the elbows of the arm. Tie the servo to the rod like in the image below:

![add rod](https://github.com/mayorquinmachines/LitterBug_donkey/blob/dev/docs/assets/build_hardware/insert_rod_tie_servo.jpg?raw=true)

Your end result should look something like this:

![complete build](https://hackster.imgix.net/uploads/attachments/620584/litterbug_1_Tzamlypkku.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

Congrats! You've successfully built a LitterBug! Follow the next Drive it instructions to configure the software to drive your rover.