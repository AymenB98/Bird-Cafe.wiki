
# How to build the Bird Cafe
![WikiPicBC](https://user-images.githubusercontent.com/69791092/114303092-35188900-9ac4-11eb-9b49-6fd54ef109f7.png)
# Hardware
## To build your own Bird Cafe you will require:
* 1 Raspberry Pi with pi-camera I/O (e.g Raspberry Pi 4b)
* 1 ultrasonic distance sensor
* 1 Raspberry Pi Camera Module V2
* 1 5V portable powerbank
* 1 breadboard
* 5+  m/f jumper wires
* 2+ resistors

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
to the terminal, this should take a photo and save it as image.jpg.

4. If your camera is set up then once again disconnect your Pi from its power source.
5. We will now begin to connect the ultrasonic sensor to the Pi
![circuitDiagramwbackground](https://user-images.githubusercontent.com/69791092/114303051-e0750e00-9ac3-11eb-9d49-37040a427f2d.png)


