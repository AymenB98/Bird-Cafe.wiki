
# How to build the Bird Cafe
![WikiPicBC](https://user-images.githubusercontent.com/69791092/114303092-35188900-9ac4-11eb-9b49-6fd54ef109f7.png)
# Hardware
## To build your own Bird Cafe you will require:
* x1 Raspberry Pi with pi-camera I/O (e.g Raspberry Pi 4b)
* x1 ultrasonic distance sensor
* x1 Raspberry Pi Camera Module V2
* x1 5V portable powerbank
* x1 breadboard
* x5+  m/f jumper wires
* x1 330Ω resistor (R1)
* x1 470Ω resistor (R2)

## Instructions
1. To begin setting up your Bird Cafe first make sure your Raspberry Pi is disconnected from all power sources
2. Next connect the Pi Camera Module ribbon to the camera I/O with the blue part of the cable towards the USB ports.
3. Setup the camera by connecting the power to your pi and logging in. Add the following to the terminal:
```
sudo apt-get-update
```
```
sudo apt-get-upgrade
```
then open the Raspberry Pi configuration menu by running:
```
sudo raspi-config
```
Navigate to _5 Interfacing Options_ and hit Enter.

Then hit enter on _P1 Camera_ to enable it, select finish and reboot your Pi.

You can test if this has worked by inputting:
```
raspistill -o image.jpg
```
to the terminal, if it has been set up correctly this will take a photo and save it as image.jpg.

4. If your camera is set up then once again disconnect your Pi from its power source.
5. We will now begin to connect the ultrasonic sensor to the Pi, a wiring diagram for the Raspberry Pi 4b can be found at the bottom of this instruction set and is what these instruction are based off. Wire up the pins as follows.
6. Connect pin 2 (5V power) to the VCC line of the ultrasonic sensor.
7. Connect pin 6 (Ground) to the ground line of the ultrasonic sensor.
8. Connect pin 12 (GPIO 18) to the trigger pin of the ultrasonic sensor.
9. For the echo pin we will use a voltage divider to lower the output voltage from the ultrasonic sensor from 5V to 3.3V as this is all GPIO pins will tolerate. To do this, connect the echo pin to R1, then connect the other leg of R1 to both pin 18 (GPIO 24) and R2. Finally connect the other leg of R2 to ground. R1 and R2 do not necessarily need to be 330Ω and 470Ω as all that is important is that the voltage is lowered from 5V to near 3.3V, however, these are standard resistors which will achieve this.
10. The ultrasonic sensor should now be connected and the hardware setup complete. Jump to the software setup to get your Bird Cafe up and running!

![circuitDiagramwbackground](https://user-images.githubusercontent.com/69791092/114303051-e0750e00-9ac3-11eb-9d49-37040a427f2d.png)

Instructions based on: 

https://tutorials-raspberrypi.com/raspberry-pi-ultrasonic-sensor-hc-sr04/
https://thepihut.com/blogs/raspberry-pi-tutorials/16021420-how-to-install-use-the-raspberry-pi-camera


