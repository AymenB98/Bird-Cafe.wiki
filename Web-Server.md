This code also enables the user to view statistics about their bird feeder from any device on the same Wi-Fi network as their Pi. To get the IP address of their Pi, all the user needs to do is open a terminal and enter the following command: 
```
hostname -I
```
They will get an IP address that looks like:
```
192.xxx.y.z
```
This is permanent so the user does not need to do this every time they wish to access the webpage hosted by this server. The user can enter this in a browser on any device and they will see the following webpage:


![webpage](https://user-images.githubusercontent.com/60265156/113185756-c1b68200-924e-11eb-8daa-f41177f06e70.PNG)


As you can see, this screengrab was taken on the Raspberry Pi by entering "localhost" into the search bar.

*** This was based on instructions found on: https://www.raspberrypi.org/documentation/remote-access/web-server/nginx.md

