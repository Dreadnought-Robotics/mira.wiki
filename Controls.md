# Coordinate System
The coordinate system is different between OpenCV + ZED, ROS and Ardupilot, Throughout most of the stack, the ROS coordinate convention is used, and there are utility conversion functions between the other coordinate systems to ROS and vice versa, See [coordinate.py](https://github.com/Dreadnought-Robotics/mira/blob/master/src/dependencies/utils/utils/lib/coordinate.py)

Reference:
- ROS [Coordinate System](https://www.ros.org/reps/rep-0103.html) [Coordinate Frames](https://www.ros.org/reps/rep-0105.html)
- OpenCV [Coordinate System](https://learnopencv.com/geometry-of-image-formation/)
- ArduPilot [NED](https://docs.px4.io/main/en/contribute/notation)

# Transforms

# Tuning
# PID Tuning
Any node that uses the `PID_Controller` class from `control_utils`, can be tuned using the included `tuner.py`, To tune a specific PID controller, give it a unique name like (video_yaw) and then launch the tuner like this:
```
ros2 run control_utils tuner.py --ros-args -p prefix:=video_yaw
```

It should show a TUI like this:
<img width="1844" height="912" alt="image" src="https://github.com/user-attachments/assets/377ca290-fee6-4d23-ae05-fecee273c647" />

>[!WARNING]
>The tuner isnt perfect - please be careful in usage