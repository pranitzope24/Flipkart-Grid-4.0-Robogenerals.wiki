# Running Necessary Instances

## Checklist
1. Have ROS, Mavros, Mavproxy, screen and nano/vim installed.
2. In your apm.launch file (ideal path : `/opt/ros/melodic/share/mavros/launch/apm.launch` or just `roscd mavros`), make sure respawn mavros is set to true 
```xml
<arg name="respawn_mavros" default="true"/>
```
3. All electronic connections are proper, GPS is at a height away from all circuits and all the calibrations are proper.
4. Radio should have Stabilize, Guided and Land/RTL mode set on the switches for easy failsafe.


## Pre-Setup
- SSH in your terminal or Putty
- If you have a usb connection to Pixhawk or APM, execute the following
```bash
sudo chmod a+rw /dev/ttyACM0
```
- This enables your port connection to be read and written, that is it can be used for communication like a serial connection (in which case, you'll have to do `/dev/ttyS0`.

## Screen and running other necessary software
_NOTE : Please learn how to use Linux screen and nano or vim editor._

```bash
screen

# Ctrl + AC = New window
# Ctrl + AN = Next Window
# Ctrl + AP = Previous Window
# Ctrl + AA = Recent Window

##### Window 1 
mavproxy.py --master=/dev/ttyACM0 --out=udp:192.168.XXX.XXX:14550 #(your computer's IP address)

# (--master is only necessary if you have multiple instances if ardupilot running OR its not being detected.)
# (--out is only required if you want to access data using the UDP Protocol)

##### Window 2
roslaunch mavros apm.launch

##### Window 3
rosrun [package_name] [script_name]
```