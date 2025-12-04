# ISSUES

## Workspace / Building

- **Building a single package**:
Do this when some package is failing to build and stopping something like the control master from working

```
colcon build --packages-select=<package-name>
```

- 
```
CMake Error at /opt/ros/jazzy/share/ament_cmake_target_dependencies/cmake/ament_target_dependencies.cmake:77 (message):
  ament_target_dependencies() the passed package name 'camera_info_manager'
  was not found before
Call Stack (most recent call first):
  CMakeLists.txt:35 (ament_target_dependencies)
```
When you get something like this, you have forgotten find_package() in your CMakeLists

# TIPS & TRICKS

## Networking

**To connect your laptop to the raspberry pi**, open the computer's ethernet configuration and configure it something like this \
<img alt="image" src="https://github.com/user-attachments/assets/7e9fc099-5647-4ad1-882e-9273de522935" /> 

Use your own random number after `192.168.2.` and not `41` (That's mine)

**To simplify ssh connections to the device**, (This is for RPI / JETSON) Install `avahi-daemon` and enable the `avahi` service, This should allow you to connect to the device using a command like this
```
ssh <username>@<hostname>.local
# example:
# ssh dntpi@dntpi.local
```

**To allow X11 windows to pass through an SSH connection**, Use your ssh like this
```
ssh -X dntpi@192.168.2.3
# Note the -X that you need
```

## Camera Feed
To examine the camera feed without using ROS and to have a half decent framerate, you can use ffmpeg to create a h264 or mjpeg stream to your laptop

ON RASPBERRY PI:
```
ffmpeg -f v4l2 -input_format mjpeg -video_size 1280x720 -framerate 30 -i /dev/video0 -c:v copy -f mjpeg udp://192.168.2.42:8554
```
Replace `192.168.2.42` with your laptop's IP address

ON LAPTOP:
```
ffplay -fflags nobuffer -flags low_delay -strict experimental -probesize 32 -sync ext udp://0.0.0.0:8554
```

## Device Setup

**To setup udev rules**, Use the values from `lsusb` or `lsusb -vvv` and the following template for your udev rules,
```

# FOR PIXHAWK
SUBSYSTEM=="tty", ATTRS{idVendor}=="26ac", ATTRS{idProduct}=="0032", MODE="0666", SYMLINK+="Pixhawk"

# FOR CAMERA
SUBSYSTEM=="usb", ATTR{idVendor}=="046d", ATTR{idProduct}=="082d", MODE="0666"
SUBSYSTEM=="video4linux", GROUP="video", MODE="0666"

```

Put this file as `96-mira.rules` in /etc/udev/rules.d

**To use a new / different camera**, Modify / add another launch file in `mira2_perception`, copy the template from [camera_1.launch](https://github.com/davidnoronha1/mira/blob/master/src/mira2_perception/launch/camera_1.launch) and **always change the following attributes**: vendor id, product id & serial number
You can find the corresponding values for these attributes from `lsusb -vvv`

**To extract images from a ROS bag**, Use [rosbag2images](https://github.com/CyberAgentAILab/rosbag2images) or if otherwise [this script](https://gist.github.com/davidnoronha1/b9ff2cc346d70703c63c5d3e43aaab9e)