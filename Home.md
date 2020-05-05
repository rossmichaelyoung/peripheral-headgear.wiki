Welcome to the peripheral-headgear wiki!

## Running The Demo
The file lidar_and_haptic.py integrates the files one_motor.py and Lidar.py together. When the LIDAR detects something in a range less than 100 cm, the vibration motor buzzes. No GPIO configuration is set in this file because busio automatically sets the configuration to GPIO.BCM

To run any file:
```
python3 file_name.py
```
or
```
sudo python3 file_name.py
```
## The Computer Vision Algorithm
The computer vision lagorithm uses Python 3 and OpenCV. You can read about dowloading OpenCV [here](https://pypi.org/project/opencv-python/). If you're using the Linux subsystem in Windows, then you'll need to download [XMING](https://sourceforge.net/projects/xming/) and export display using:
```
 export DISPLAY=:0
 ```
detector.py, HOG.xml, and a video named "input.mp4" can be ran using:
```
python detector.py
```
