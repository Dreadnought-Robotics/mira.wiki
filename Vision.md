## Camera Subsystem

To launch use
```
make camera_1 # Bottom Camera
make camera_2 # Front Camera
```

To view use
```
ros2 run rqt_image_view rqt_image_view
```

If the node exits immediatley with no message then do the following:
```
export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libunwind.so.8
```