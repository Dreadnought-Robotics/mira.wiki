This is documenting how to setup the AUV in ROV mode for dataset collection or whatever, from a programming perspective, instructions for what happens we'll cover in-person or here if anyone feels like adding

<img width="1287" height="820" alt="image" src="https://github.com/user-attachments/assets/e7ca9061-25c4-40d0-a398-af6fef46f343" />

The following instructions require you to have sourced the ROS workspace, ROS distro and venv like detailed in README.md

## ON RASPBERRY PI
```
make alt_master
```

or 
```
ros2 launch mira2_control_master alt_master.launch
```

## ON LAPTOP
```
ros2 run joy joy_node
ros2 run mira2_rov joystick_exe
```