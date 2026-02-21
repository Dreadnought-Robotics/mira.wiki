See Also: [QGC & Pixhawk](https://github.com/davidnoronha1/mira/wiki/QGC-&-Pixhawk) for direct control

This is documenting how to setup the AUV in ROV mode for dataset collection or whatever, from a programming perspective, instructions for what happens we'll cover in-person or here if anyone feels like adding

<img alt="image" src="https://github.com/user-attachments/assets/122a94e6-4245-4954-a3ac-5b8d708d2b5b" />

The following instructions require you to have sourced the ROS workspace, ROS distro and venv like detailed in README.md

## ON ONBOARD COMPUTE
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