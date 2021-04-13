# Drivers
The drivers are the software interface for the hardware devices - they are the code that lets the camera and the ultrasonic sensor work. Setting these up will require the user to install a few packages and then build the code as detailed in this Wiki.

## Required Packages
* **WiringPi** - Found at: http://wiringpi.com/download-and-install/

* **Raspicam** - Found at: https://github.com/cedricve/raspicam

* **CMake** - Found at: https://cmake.org/download/

## Instructions
If you have WiringPi, Raspicam, and CMake packages already installed on your Raspberry Pi then you can skip to step X, otherwise follow through the relevant steps below.

### Installing WiringPi
1. To install the WiringPi library on your Raspberry Pi run the following in your terminal:
```
sudo apt-get install wiringpi
```


