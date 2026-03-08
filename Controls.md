# Coordinate System
The coordinate system is different between OpenCV + ZED, ROS and Ardupilot, Throughout most of the stack, the ROS coordinate convention is used, and there are utility conversion functions between the other coordinate systems to ROS and vice versa, See [coordinate.py](https://github.com/Dreadnought-Robotics/mira/blob/master/src/dependencies/utils/utils/lib/coordinate.py)

Reference:
- ROS [Coordinate System](https://www.ros.org/reps/rep-0103.html) [Coordinate Frames](https://www.ros.org/reps/rep-0105.html)
- OpenCV [Coordinate System](https://learnopencv.com/geometry-of-image-formation/)
- ArduPilot [NED](https://docs.px4.io/main/en/contribute/notation)

# Transforms & Poses
**Transform** is the mathematical relationship (translation + rotation) between two coordinate frames. **Pose** is the position and orientation of an object/frame expressed *relative to a specific reference frame* — essentially a transform from a reference frame to that object's frame.

In TF2, `frame_id` is the **parent frame** (the "from" frame) and `child_frame_id` is the **child frame** (the "to" frame). The transform answers: *"where is the child, expressed in the parent's coordinates?"*

[TF2 Tutorials](https://docs.ros.org/en/rolling/Tutorials/Intermediate/Tf2/Tf2-Main.html)

---

### Examples

```python
# 1. Robot base relative to the world/map
t.header.frame_id = "map"           # parent
t.child_frame_id = "base_link"      # child
# → "where is the robot base in the map?"

# 2. Camera mounted on the robot
t.header.frame_id = "base_link"     # parent
t.child_frame_id = "camera_link"    # child
# → "where is the camera relative to the robot base?"

# 3. Lidar mounted on the robot
t.header.frame_id = "base_link"
t.child_frame_id = "lidar_link"

# 4. An object detected by the camera
t.header.frame_id = "camera_link"
t.child_frame_id = "detected_object"
```

The TF tree flows: `map → odom → base_link → camera_link → detected_object`, and TF2 lets you look up the transform between **any two frames** in the tree automatically.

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

# Behaviour Tree
The plan is for all future tasks to be converted to behaviour trees, Which look like this: 
<img width="1984" height="1155" alt="image" src="https://github.com/user-attachments/assets/9a767f35-6b6d-4238-bf99-eb2643a04a3a" />

Right now the bucket task and an example task in [https://github.com/Dreadnought-Robotics/mira/tree/master/src/mira2_actions](mira2_actions), To visualize the behaviour tree, You can run `ros2 launch mira2_actions mira2_actions_launch.py` to generate a `mira2_bt_models.xml` , There is a [https://github.com/Dreadnought-Robotics/mira/blob/master/src/mira2_actions/mira2_bt_models.xml](default one) in mira2_actions;

You can use [https://www.behaviortree.dev/groot/](Groot2) to load the generated XML file which contains the action definitions, you can then load the behaviour tree, which uses the actions that were defined. 

You can also connect to the live running node from Groot2 using the address `{MACHINE_IP}:1337` where MACHINE_IP is the IP of the machine running the mira2_action_server