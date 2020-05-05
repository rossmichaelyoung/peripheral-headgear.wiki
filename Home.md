Welcome to the peripheral-headgear wiki!
## Organization
Code to control a LIDAR connected to a Raspberry Pi via its I2C GPIO pins can be found in the input folder. Within "input/computer vision", an OpenCV program, to be used with a regular (non-thermal) camera, can be found. 

Code to control vibration motor(s) connected to a Raspberry Pi via its GPIO pins can be found in the output folder. At the top of all files that use vibration motor(s), make sure to check which GPIO pin(s) is/are specified in that file and which GPIO configuration is being used (GPIO.BOARD or GPIO.BCM), as this changes the number associated with the same GPIO pin.

Within the output folder, the "bluetooth-communication" folder sends information from one pi to another pi that is connected to two vibration motors. A continuation of our project would use Bluetooth to communicate between an input device and our vibration motors, instead of having both our input device and vibration motor(s) connected to the same raspberry pi.
## Our Project
The file lidar_and_haptic.py integrates the files one_motor.py and Lidar.py together. When the LIDAR detects something in a range less than 100 cm, the vibration motor buzzes. As an object gets closer to the user, the vibration motor buzzes for less time each buzz, but also, buzzes more frequently. No GPIO configuration is set in this file because busio automatically sets the configuration to GPIO.BCM. Connect a LIDAR to a Raspberry Pi's I2C and a vibration motor to that same Pi's GPIO pin 23. Then run:
```
sudo python3 lidar_and_haptic.py
```

To run any file in this repository:
```
python3 file_name.py
```
or
```
sudo python3 file_name.py
```
## The Computer Vision Algorithm
The computer vision algorithm uses Python 3 and OpenCV. You can read about downloading OpenCV [here](https://pypi.org/project/opencv-python/). If you're using the Linux subsystem in Windows, then you'll need to download [XMING](https://sourceforge.net/projects/xming/) and export display using:
```
 export DISPLAY=:0
 ```
detector.py, HOG.xml, and a video named "input.mp4" can be ran using:
```
python detector.py
```
## Bluetooth Communication between Raspberry Pis

Run listen.py before running send.py.
Otherwise, send.py will crash if run first because it needs to connect to the host in listen.py, which becomes a known host once listen.py is running.

hostMACAddress and serverMACAddress need to be the same MAC Address.
Replace the shown MAC addresses in listen.py and send.py with the MAC address of the raspberry pi that will act as your server.

```
python3 listen.py
```
then
```
python3 send.py
```