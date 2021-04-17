Before trying to build the Smart Bird cafe make sure you have QT libraries installed, as this is a QT based GUI.

To do this on a Raspberry Pi you can use the apt-get package manager and the following commands in terminal
```
apt-get install qtdeclaritive5-dev-tools
apt-get install libqwt-qt5-dev
apt-get install qt5-image-formats-plugin

```
This will install the necessary QT libraries for this GUI.
After cloning this repository, to build the cafe go to the BirdCafe/gui directory in terminal and use the following commands
```
cmake.
make
```
and use 
```
./smartbirdcafe
```
to run the GUI.

The Cafe is now ready to go and can be moved to your feeding table to snap pictures of any birds that visit it.

Make sure that the camera and ultrasonic sensor are pointing where you expect birds to stand, to get the best pictures.

🐤