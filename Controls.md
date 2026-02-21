# PID Tuning
Any node that uses the `PID_Controller` class from `control_utils`, can be tuned using the included `tuner.py`, To tune a specific PID controller, give it a unique name like (video_yaw) and then launch the tuner like this:
```
ros2 run control_utils tuner.py --ros-args -p prefix:=video_yaw
```

It should show a TUI like this:
<img width="1844" height="912" alt="image" src="https://github.com/user-attachments/assets/377ca290-fee6-4d23-ae05-fecee273c647" />

>[!WARNING]
>The tuner isnt perfect - please be careful in usage