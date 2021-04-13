# Drivers
The drivers are the software interface for the hardware devices - they are the code that lets the camera and the ultrasonic sensor work. Setting these up will require the user to install a few packages and then build the code as detailed in this Wiki.

## Required Packages
* **WiringPi** - Found at: http://wiringpi.com/download-and-install/

* **CMake** - Found at: https://cmake.org/download/

* **Raspicam** - Found at: https://github.com/cedricve/raspicam

## Instructions
If you have WiringPi, CMake, and Raspicam packages already installed on your Raspberry Pi then you can skip to step 12, otherwise follow through the relevant steps below.

### Installing WiringPi
1. To begin, first check that WiringPi is not already installed by running:
```
gpio -v
```
in your terminal. If it tells you _gpio: command not found_ then you do not have it already installed.

2. To begin installation type:
```
cd
git clone git://git.drogon.net/wiringPi
```
3. To then build the library type the following into the terminal:
```
cd ~/wiringPi
./build
```
4. When this is finished, run 
```
gpio -v
```
again in your terminal and this time it should show that you have the latest version of WiringPi installed. 

### Installing CMake

5. You can check if you already haev CMake installed by running:
```
cmake --version
```
if you do not, then move on to step 6.

6. To install CMake, add the following to your terminal.
```
sudo apt-get install cmake
```
7. CMake should now be installed on your Pi, check using:
```
cmake --version
```

### Installing Raspicam

8. To install raspicam, run:
```
git clone https://github.com/cedricve/raspicam.git
```
9. Then move to the raspicam directory and create a new directory, 'build':
```
cd raspicam
mkdir build
```
10. Now move into your newly created build directory and run CMake:
```
cd build
cmake ..
```
11. Finally compile ,install, and update the ldconfig
```
make
sudo make install
sudo ldconfig
```
and raspicam should now be installed.

### Drivers Setup

 12. Now that you have all the necessary packages installed it's time to build the drivers, to do this navigate to the Bird-Cafe directory and create a 'Photos' directory, this is where any images you capture with the Bird Cafe will be saved to.
 ```
 cd Bird-Cafe
 mkdir Photos
 ```
> Note: It is important that 'Photos' is spelled with a capital P or images will not be saved correctly.

13. Now navigate inside the 'Drivers' directory and create another new directory, named 'build':
```
cd drivers
mkdir build
```
14. Navigate inside this 'build' directory, run CMake and then make:
```
cd build
cmake ..
make
```
The drivers are now built and ready to run.

> Instructions based on:
>
> https://github.com/cedricve/raspicam/blob/master/README.md
>
> https://cgold.readthedocs.io/en/latest/first-step/installation.html
>
> http://wiringpi.com/download-and-install/


